---
name: dolphinscheduler-sql-etl-refactor
description: 用于优化按月/按日调度的 ETL SQL，或将 Apache DolphinScheduler SQL 脚本中的硬编码日期（年、年月、完整日期 YYYY-MM-DD / YYYYMMDD、日期/月份列表与区间）改写为基于 ${system.biz.date}（YYYYMMDD）的动态当期表达式（默认调度日期所在当月/当日）。面向 GaussDB(DWS)/PostgreSQL 兼容方言，覆盖日期参数化、跨年跨月安全、性能重构、CTE 改写与验收校验。
agent_created: true
---

# DolphinScheduler SQL ETL 优化与日期参数化

## 1. 定位与适用场景

本 Skill 对按月/按日/按周/按季/按年调度的 ETL SQL 同时完成两件事：① 在保持业务口径与结果一致的前提下优化执行效率；② 把硬编码日期改写为基于 `${system.biz.date}`（格式 `YYYYMMDD`）的动态表达式，默认取**调度日期所在周期**（月粒度=当月、日粒度=当日），并兼容跨年/跨月/跨日边界。

目标方言：GaussDB(DWS) / OpenGauss / PostgreSQL 兼容语法（`to_char`、`to_date`、`date_trunc`、`interval`、`extract`、`nvl`、`grouping sets`、`string_agg` 等）。

**触发条件**：SQL 中出现以下任一硬编码日期写法，且需统一参数化或优化：

- 年月/年：`'202610'`、`'2026'`、`'2026Y0010'`、`'202512'`、`'2026-01'` 至 `'2026-10'` 月份列表；
- 完整日期/日键：`'2026-11-01'`、`'20261101'`、`date '2026-11-01'`、`'2026-11-01 00:00:00'`、日期列表 `in ('2026-11-01', …)`、区间 `between '2026-11-01' and '2026-11-30'`；
- 日期与年月/年的转换：`substr(qsrq,1,10)`、`to_char(dt,'YYYYMM')`、`to_date('20261001','YYYYMMDD')`、`extract(year/month/day from col)`；
- 慢 SQL：多余 join、重复表扫描、物理中间表、可下推但未下推的过滤、可用 `GROUPING SETS` 一次产出明细与合计的场景。

**不适用**：自定义财年/自定义周起始日（需业务先明确口径，再按同样参数化方法处理）；需要动态改表名/字段名的跨年版本切换（SQL 参数无法替换对象标识符，应保留原标识符并显式说明）。

## 2. 输入与输出

| 输入项 | 必需 | 说明 |
|---|---|---|
| `source_sql` | 是 | 原始可执行 SQL 全文（含 `delete`/`insert`/`create`） |
| `biz_date_param` | 是 | 调度参数，默认 `${system.biz.date}`（`YYYYMMDD`） |
| `target_month_rule` | 否 | 目标数据月规则，默认「调度日期所在自然月」；仅显式要求时改「上一自然月」 |
| `target_date_rule` | 否 | 目标数据日规则，默认「调度日期当日」；仅显式要求时改「前一日/指定偏移日」 |
| `reference_sql` | 否 | 已参数化/已优化的参考脚本，用于对齐命名与写法 |
| `business_notes` | 否 | 必须保留的特殊口径、疑似缺陷、禁止改动的公式 |

**输出**：

1. 完整脚本 `<原脚本名>_优化参数化.sql`；
2. 改造说明 `改造说明_<主题>.md`，含：动态日期口径与 `p` CTE 列定义、硬编码替换清单（`# | 原位置 | 原硬编码 | 替换表达式`）、性能优化点、疑似笔误/口径风险与待业务确认项、验收与抽查结果；
3. 对话总结：产物路径、关键替换表、关键风险（不重复粘贴整段 SQL）。

## 3. `p` CTE 与日期参数化

在任意语句最前定义 `p` CTE。基准日期：月粒度用目标月首日 `m_start`（默认调度日期所在自然月首日，**不加偏移**），日粒度用目标日 `d_start`（默认调度日期当日，**不加偏移**）。`p` 列**按需声明**：只保留正文实际引用的列；`m_start`/`d_start` 只作内层基日期，不对外输出。

> **口径约定**：默认窗口为**当前日期所在周期**。仅当用户显式要求「上月/上一个自然月/上月同期」或「昨日/前一日」时，才对基准日期追加 `- interval '1 month'` / `- interval '1 day'`。遇到未说明口径的历史脚本，默认按当期处理并在说明中写明。

### 3.1 月粒度列（按需取用，不要整段照抄）

```sql
with p as (
    select to_char(m_start, 'YYYYMM')                                              as month_id,
           to_char(m_start, 'YYYY')                                                as fiscal_year,
           to_char(m_start, 'YYYY') || 'Y' || lpad(to_char(m_start, 'MM'), 4, '0') as datatime_cur,
           to_char(m_start - interval '1 year', 'YYYY') || 'Y0012'                as datatime_last,
           to_char(m_start - interval '1 year', 'YYYY') || '12'                   as last_month_id,
           to_char(m_start, 'YYYY') || '-01-01'                                    as cur_start,
           to_char(m_start + interval '1 month', 'YYYY-MM-DD')                     as cur_end,
           to_char(m_start - interval '1 year', 'YYYY') || '-01-01'                as last_start,
           to_char(m_start + interval '1 month' - interval '1 year', 'YYYY-MM-DD') as last_end
    from (
        select date_trunc('month', to_date(${system.biz.date}, 'YYYYMMDD')) as m_start
    ) d
)
```

| 列 | 表达式（基 `m_start`） | 含义与示例 |
|---|---|---|
| `m_start` | `date_trunc('month', to_date(${system.biz.date},'YYYYMMDD'))` | 目标月首日；默认 `202502xx→2025-02-01`、`202601xx→2026-01-01`；显式上月口径再 `- interval '1 month'` |
| `month_id` | `to_char(m_start,'YYYYMM')` | 目标月 `YYYYMM`，对应 `month_id`/`pe_id` |
| `fiscal_year` | `to_char(m_start,'YYYY')` | 目标月所属年 `YYYY` |
| `datatime_cur` | `to_char(m_start,'YYYY')\|\|'Y'\|\|lpad(to_char(m_start,'MM'),4,'0')` | 当前表 `datatime`，如 `2026Y0010` |
| `datatime_last` | `to_char(m_start - interval '1 year','YYYY')\|\|'Y0012'` | 上年年末报表 `datatime`，如 `2025Y0012` |
| `last_month_id` | `to_char(m_start - interval '1 year','YYYY')\|\|'12'` | 上年年末快照 `month_id`，如 `202512` |
| `cur_start` | `to_char(m_start,'YYYY')\|\|'-01-01'` | 目标年年初，`qsrq` 闭区间起点 |
| `cur_end` | `to_char(m_start + interval '1 month','YYYY-MM-DD')` | 目标月次月 1 日，开区间终点（含整个目标月） |
| `last_start` | `to_char(m_start - interval '1 year','YYYY')\|\|'-01-01'` | 上年年初 |
| `last_end` | `to_char(m_start + interval '1 month' - interval '1 year','YYYY-MM-DD')` | 上年同期次月 1 日 |

> 显式「上一自然月」口径：仅把内层 `m_start` 改为 `date_trunc('month', to_date(${system.biz.date},'YYYYMMDD')) - interval '1 month'`，其余列表达式不变。

**声明规则**：① 每声明一列，正文至少引用一次，交付前删除未引用列；② 仅在说明文档做跨年核对、SQL 未用到的列不声明；③ 列名保持本表约定，新增列在表后补充说明。

**跨年自检（默认当月口径）**：

| `${system.biz.date}` | `month_id` | `fiscal_year` | `last_month_id` | `datatime_cur` |
|---|---|---|---|---|
| `20250215` | `202502` | `2025` | `202412` | `2025Y0002` |
| `20260115` | `202601` | `2026` | `202512` | `2026Y0001` |
| `20261101` | `202611` | `2026` | `202512` | `2026Y0011` |
| `20261215` | `202612` | `2026` | `202512` | `2026Y0012` |

### 3.2 日粒度列（按需声明）

`${system.biz.date}` 是 `YYYYMMDD` 文本，**必须先 `to_date(...,'YYYYMMDD')` 转为日期再运算/截断**；输出按目标列类型选择 `to_char`（字符列）或保留 date/timestamp（date/timestamp 列）。日粒度默认取当日，不偏移。

```sql
with p as (
    select to_char(d_start, 'YYYY-MM-DD')                    as biz_date,   -- '2026-11-01'
           to_char(d_start, 'YYYYMMDD')                      as day_id,     -- '20261101'
           to_char(d_start + interval '1 day', 'YYYY-MM-DD') as day_end,    -- 次日，半开区间终点
           to_char(d_start - interval '1 day', 'YYYY-MM-DD') as prev_day    -- 前一日
    from (
        select to_date(${system.biz.date}, 'YYYYMMDD') as d_start  -- 默认当日；显式昨日再 - interval '1 day'
    ) d
)
```

| 列 | 表达式（默认当日） | 含义与示例（`${system.biz.date}=20261101`） |
|---|---|---|
| `d_start` | `to_date(${system.biz.date},'YYYYMMDD')` | 目标日（date）；显式昨日 `- interval '1 day'` → `2026-10-31` |
| `biz_date` | `to_char(d_start,'YYYY-MM-DD')` | 标准日期字符串，字符列比较/输出 |
| `day_id` | `to_char(d_start,'YYYYMMDD')` | 紧凑日键 |
| `day_end` | `to_char(d_start + interval '1 day','YYYY-MM-DD')` | 次日边界，`[d_start, day_end)` 半开区间 |
| `day_ts_start` | `to_date(...)` 或 `to_timestamp(${system.biz.date},'YYYYMMDD')` | timestamp 列按 `ts >= start and ts < start + interval '1 day'` |
| `month_start` / `month_end` | `date_trunc('month', d_start)` / `+ interval '1 month'` | date/timestamp 列当月半开区间 |
| `month_start_char` / `month_end_char` | `to_char(date_trunc('month', d_start),'YYYY-MM-DD')` / `to_char(... + interval '1 month','YYYY-MM-DD')` | 字符列（`YYYY-MM-DD`）当月半开区间 |
| `year_id` / `year_start` / `year_end` | `to_char(date_trunc('year', d_start),'YYYY')` / `date_trunc('year', d_start)` / `+ interval '1 year'` | 年度取值与区间 |
| `week_start` / `week_end` | `date_trunc('week', d_start)` / `+ interval '7 days'` | 周区间；`week` 以**周一**为起点 |
| `quarter_start` / `quarter_end` | `date_trunc('quarter', d_start)` / `+ interval '3 months'` | 季度半开区间 |
| `last_year_day` | `to_char(d_start - interval '1 year','YYYY-MM-DD')` | 上年同日（`2/29` 平年落 `2/28`） |
| `last_month_day` | `to_char(d_start - interval '1 month','YYYY-MM-DD')` | 上月同日（月末 `3/31→2/28`，需业务确认） |

> 正文若需直接拿 date 类型边界（`dt >= p.d_start`、`dt < p.month_end`），把 `d_start`/`month_start`/`month_end` 等日期列加入 `p` 的 select，未用到的不加。

### 3.3 日期格式转换速查

| 源 → 目标 | 表达式 |
|---|---|
| `YYYYMMDD` → date | `to_date(${system.biz.date},'YYYYMMDD')` |
| `YYYY-MM-DD` → date | `to_date('2026-11-01','YYYY-MM-DD')` |
| date/timestamp → `YYYY-MM-DD` / `YYYYMMDD` / `YYYYMM` / `YYYY` | `to_char(dt,'YYYY-MM-DD')` / `'YYYYMMDD'` / `'YYYYMM'` / `'YYYY'` |
| date/timestamp → 年月日数值 | `extract(year/month/day from dt)` |
| 字符 `YYYY-MM-DD` → 月首日/月键 | `date_trunc('month', to_date(dt,'YYYY-MM-DD'))` / `to_char(...,'YYYYMM')` |
| 月键 `YYYYMM` → 月首日/次月首日 | `to_date(month_id\|\|'01','YYYYMMDD')` / `+ interval '1 month'` |
| 字符 `YYYY-MM-DD` → `YYYYMMDD` | `to_char(to_date(s,'YYYY-MM-DD'),'YYYYMMDD')` |
| 字符列比较 | 用 `to_char` 结果比较，不 `cast` 成 date（避免隐式转换/索引失效） |
| date/timestamp 列比较 | 用 `to_date` 日期边界比较 |

### 3.4 替换规则（按目标列类型）

| 原硬编码形态 | 替换为 |
|---|---|
| 字符列 `dt = '2026-11-01'`（`YYYY-MM-DD`） | `p.biz_date` |
| 字符列 `dt = '20261101'`（`YYYYMMDD`） | `p.day_id` |
| date/timestamp 列 `dt = '2026-11-01'` | `dt >= p.d_start and dt < p.d_start + interval '1 day'` |
| `dt in ('2026-11-01',…,'2026-11-07')` | `dt >= p.d_start and dt < p.d_start + interval '7 days'`；不连续枚举保留 `in (…)` 逐日列出 |
| `dt between '2026-11-01' and '2026-11-30'`（整月） | date 列 `dt >= p.month_start and dt < p.month_end`；字符列 `to_char` 包装边界；单日用 `[d_start, d_start+1 day)` |
| `substr(qsrq,1,10) = '2026-11-01'` | `qsrq >= p.biz_date and qsrq < p.day_end` |
| `substr(qsrq,1,10) in ('2026-11-01',…)` | `qsrq >= p.month_start_char and qsrq < p.month_end_char` |
| `substr(qsrq,1,7) = '2026-11'` / `to_char(qsrq,'YYYYMM') = '202611'` | `p.month_id` |
| `month_id = '202610'` / `'202512'` | `p.month_id` / `p.last_month_id` |
| `fiscal_year = '2026'` | `p.fiscal_year` |
| `datatime = '2026Y0010'` / `'2025Y0012'` | `p.datatime_cur` / `p.datatime_last` |
| `month_id in ('202512','202610')` | `month_id in (p.last_month_id, p.month_id)` |
| `substr(qsrq,1,7) in ('2026-01',…,'2026-10')` | `qsrq >= p.cur_start and qsrq < p.cur_end` |
| `substr(qsrq,1,7) in ('2025-01',…,'2025-10')`（上年同期） | `qsrq >= p.last_start and qsrq < p.last_end` |
| `substr(qsrq,1,4) = '2026'` | `substr(qsrq,1,4) = p.fiscal_year` |
| `extract(year from dt) = 2026` | `extract(year from dt) = extract(year from p.d_start)`（`p` 需 `cross join` 或标量子查询引用） |
| `select '2026-11-01'::date` / `date '2026-11-01'` | `p.d_start` |
| `pe_id = '202610'` 或上月动态写法 | 统一 `p.month_id`；原文若为上月动态写法，按默认当月口径改写并标注差异 |
| 固定日期区间（`qsrq >= '2026-01-01' and qsrq < '2026-02-01'`） | 当月口径改 `p.month_start_char`/`p.month_end_char`（date 列用 `p.month_start`/`p.month_end`） |
| 子查询内引用 `p` | 子查询 `from` 加 `cross join p` |

**类型一致性**：比较符两侧必须同类型。字符列不做 `dt::date = p.d_start`（失去分区裁剪），date 列不做 `to_char(dt,'YYYY-MM-DD') = p.biz_date`（索引失效）；默认用半开区间 `>= start and < end` 兼容 date 与 timestamp，且**不用 `between ... '23:59:59'`**（漏毫秒/触发类型转换）。

## 4. 核心流程

### 步骤 1：盘点硬编码与现有参数

1. 用正则与逐段阅读定位所有日期上下文：`month_id`、`fiscal_year`、`datatime`、`pe_id`、`qsrq`、`substr(qsrq,…)`（前 7 位月/前 10 位日/前 4 位年）、`in ('2026-01',…)`、`in ('2026-11-01',…)`、`between …`、`fiscal_year='2026'`、`datatime='2025Y0012'`、`to_date/to_char/extract`、`delete … where month_id=/where dt=`。
2. 记录原位置、原字面量、目标列数据类型（字符/date/timestamp/数值），形成替换清单草稿。
3. 检查已使用 `${system.biz.date}` 的片段：语义正确则原样保留并注明「已动态化，不改动」；若采用上月/昨日偏移而默认口径为当期，按 3.4 改写并标注差异。

### 步骤 2：建立 `p` CTE 并替换

按第 3 节按需定义 `p`，再按目标列类型 + 口径执行 3.4 的替换。

### 步骤 3：性能优化（保持结果集与口径一致）

1. **删除物理中间表**：去掉 `drop/create table xxx_01` 多次写入，改为单条 `WITH … INSERT INTO 目标表 SELECT …`（GaussDB/OpenGauss 的 `WITH` 须在 `INSERT INTO` 之前）。公共子集用 CTE 复用。
2. **合并重复扫描**：同一明细表需同时算当年与上年同期时，一次扫描 + `sum(case when … then … else 0 end)`；需分地区明细 + 合计时，一次扫描 + `group by grouping sets ((dim1, dim2), ())` 并用 `grouping(col)=1` 识别合计行；union 各分支反复扫同一表且口径有微小差异时，同一 CTE 分别算多套列，但须逐项保留舍入、空值、`zfye=0` 分支等差异。
3. **清理无用 join**：`left join` 的表若后续完全不引用且删除不改变行数语义可删；聚合路径下若可能放大行数，须保留或改等价分组/去重。
4. **left join 改 inner join**：WHERE 已对右表字段 `is not null` 或等值过滤使左连接退化为内连接时，改 inner join 并把过滤下推。
5. **过滤前置与分区裁剪**：先用 `month_id`/`fiscal_year`/`datatime`/`bblx`/日期列过滤驱动表；把 `IN (列表)` 改半开区间；过滤后公共子集下沉到 CTE。
6. **不用物理临时表替代 CTE**；用户明确要求「尽量不用中间表」时输出单条语句（`delete` + `with … insert` 除外，沿用原 `delete` 清月逻辑）。

### 步骤 4：静态校验与交叉检查

- 扫描括号、单引号、`CASE/END` 配对；语句分号处括号深度为 0。
- 确认目标日期字面量无残留；保留的 `2026`/`2025` 只出现在表名/字段名/注释/业务名称。
- 检查 `WITH` 位置、`union all` 列数与顺序、`GROUP BY` 是否含所有非聚合的 `p` 列。
- 检查日期类型与边界匹配、区间一律半开、`to_date/to_char` 格式串与实际字面量一致。
- 报错按第 7 节排查；交付前用第 6 节验收清单确认。

## 5. 关键约束

1. **结果等价优先**：业务公式、统计口径、字段顺序、别名、`DISTINCT`、`UNION ALL`、`NVL`/`NULL` 语义、舍入顺序（先 `round` 后除 vs 先除后 `round` 必须照抄）、重复行处理不变。
2. **只参数化日期值，不动态替换表名/字段名**：`ods_tybb_qykb2026qybb_d` 等对象标识符无法用参数替换，保持原样并提示跨年度需同步调整。
3. **默认取当期且跨期安全**：月粒度 `date_trunc('month', to_date(${system.biz.date},'YYYYMMDD'))`、日粒度 `to_date(${system.biz.date},'YYYYMMDD')`；仅显式配置上月/昨日才用 `- interval '1 month'`/`- interval '1 day'`，禁止无说明偏移；跨期用 `interval` 运算而非字符串减 1；区间半开 `>= start and < end`。
4. **GaussDB/OpenGauss 语法约束**：`WITH` 在 `INSERT INTO` 前；聚合查询中 `p.fiscal_year`/`p.month_id` 要么进 `GROUP BY` 要么包进聚合函数；`GROUPING SETS` 与 `grouping()` 需目标版本支持。
5. **默认用 CTE 落地**，仅在用户明确允许时保留物理中间表并说明清理方案。
6. **不静默修复疑似缺陷**：发现月份/日期列表笔误（如 2025 列表写 `'2026-09'`、漏日/错年）或口径异常，须列出原值、疑似正确值与影响；动态区间若顺带修正，明确告知差异并让业务确认是否加排除条件。
7. **只读环境安全**：不得通过只读连接执行写操作；交付 SQL 文本与验证 SELECT，写入由用户在有权限通道执行。
8. **保留已动态化片段**：原脚本已有 `${system.biz.date}` 的 `bb`/`pe_id` 片段，除非冲突否则原样保留并注明。
9. **日期类型一致、转换显式**：任何日期转换必须先 `to_date(...,'YYYYMMDD')` 再做 `to_char`/`date_trunc`/`extract`/`+ interval`，不得直接对字符串运算；比较两侧同类型，必要时在 `p` 同时提供字符边界与日期边界。

## 6. 验收要点

- [ ] 目标硬编码已替换，`p` 变量在样例上取值正确；默认当月 `202502xx→202502`、`202601xx→202601`、默认当日 `20261101→2026-11-01/day_id=20261101/day_end=2026-11-02`、跨年 `20260101` 显式昨日 `2025-12-31` 通过；显式上月口径 `202502xx→202501`、`202601xx→202512` 通过。
- [ ] 日期/年月/年转换样例正确，列表/区间已改半开且无 `between … 23:59:59`；字符列与日期列比较类型一致。
- [ ] 业务公式、`ROUND` 顺序与位数、`NVL`、`DISTINCT`、`UNION ALL` 列顺序、`WHERE` 阈值与 NULL 处理与原来一致。
- [ ] 无物理中间表（或用户同意保留），CTE 为 `WITH … INSERT INTO … SELECT`，`WITH` 在 `INSERT` 前。
- [ ] 重复扫描/无用 join 已清理且不改变行数与聚合结果；`p` 列不触发 GROUP BY 报错。
- [ ] `p` 仅声明实际引用列，无冗余列。
- [ ] 交付物齐备：`.sql` + 改造说明（替换位置表、参数表达式、优化点、风险提示）。
- [ ] 目标库执行成功（或只读环境给出可执行的 `EXPLAIN`/`SELECT` 验证建议），无语法错误。

## 7. 常见错误与修复

| 报错/现象 | 原因 | 修复 |
|---|---|---|
| `syntax error at end of input` | `WITH` 写在 `INSERT INTO` 后，或括号/引号未配平 | 改 `WITH … INSERT INTO … SELECT`；查括号、单引号、`CASE/END` |
| `column "p.fiscal_year" must appear in GROUP BY …` | 聚合查询 SELECT 了 `p.fiscal_year`/`p.month_id` 未分组 | 在 `GROUP BY` 追加（`p` 仅一行，不改变分组结果） |
| 月份误取上月 | 无条件多加 `- interval '1 month'`（沿用旧版） | 默认不加偏移；仅显式要求上月再减 |
| `qsrq` 月份列表漏月/错年 | 手写枚举或笔误 | 改 `cur_start/cur_end` 或 `last_start/last_end` 半开区间 |
| 动态区间后某月结果不一致 | 原脚本笔误或业务排除项 | 不擅自假设，列出差异并让业务确认 |
| `insert into … with …` 报错 | GaussDB/OpenGauss 不支持该顺序 | `WITH` 移到 `INSERT INTO` 前 |
| `operator does not exist: date >= character varying` / `invalid input syntax for type date` | 日期列与字符边界混比，或格式串与字面量不匹配 | 字符列用字符串边界、date/timestamp 列用日期边界；`to_date` 格式对号 |
| 漏掉当天末尾数据 | 用 `between '…' and '…'` 或 `<=` 比较 timestamp | 改半开 `dt >= p.d_start and dt < p.d_start + interval '1 day'` |
| 周/月/年边界错位 | `date_trunc('week')` 默认周一起点；`d - interval '1 month'` 月末溢出 | 周日起点 `date_trunc('week', d + interval '1 day') - interval '1 day'`；上月末 `date_trunc('month', d) - interval '1 day'` |
| 日粒度少算/多算一天 | 默认口径误加 `- interval '1 day'` | 默认当日不偏移，仅显式昨日再减 |

## 8. 最小可用 SQL 骨架

> `p` 只列骨架实际用到的列；脚本若还需 `datatime_cur`、`cur_start/cur_end` 等，按 3.1 候选清单按需补列。

**月粒度**：

```sql
delete from schema.target_table
where month_id = to_char(date_trunc('month', to_date(${system.biz.date}, 'YYYYMMDD')), 'YYYYMM');

with p as (
    select to_char(m_start, 'YYYYMM')                          as month_id,
           to_char(m_start - interval '1 year', 'YYYY') || '12' as last_month_id
    from (
        select date_trunc('month', to_date(${system.biz.date}, 'YYYYMMDD')) as m_start
    ) d
),
src as (
    select t.*
    from schema.source_table t
    cross join p
    where t.month_id = p.month_id
)
insert into schema.target_table
select ...
from src s
left join (
    select unitid,
           sum(case when month_id = p.month_id then amt else 0 end) as amt_cur,
           sum(case when month_id = p.last_month_id then amt else 0 end) as amt_last
    from schema.detail_table
    cross join p
    where month_id in (p.month_id, p.last_month_id)
    group by unitid, p.month_id, p.last_month_id
) d on s.unitid = d.unitid;
```

**日粒度（按日调度）**：

```sql
delete from schema.target_table
where dt >= to_date(${system.biz.date}, 'YYYYMMDD')
  and dt <  to_date(${system.biz.date}, 'YYYYMMDD') + interval '1 day';

with p as (
    select to_char(d_start, 'YYYY-MM-DD')                    as biz_date,
           to_char(d_start, 'YYYYMMDD')                      as day_id,
           to_char(d_start + interval '1 day', 'YYYY-MM-DD') as day_end
    from (
        select to_date(${system.biz.date}, 'YYYYMMDD') as d_start
    ) d
)
insert into schema.target_table
select ...
from schema.source_table t
cross join p
where t.dt_char >= p.biz_date      -- YYYY-MM-DD 字符列
  and t.dt_char <  p.day_end
  -- date/timestamp 列改为：t.dt >= to_date(${system.biz.date}, 'YYYYMMDD')
  --                    and t.dt <  to_date(${system.biz.date}, 'YYYYMMDD') + interval '1 day'
;
```

> 若脚本同时含月粒度与日粒度字段，可在同一 `p` 中声明所有**实际引用到的列**，未引用的一律不写。
