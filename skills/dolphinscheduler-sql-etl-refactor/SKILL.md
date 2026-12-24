---
name: dolphinscheduler-sql-etl-refactor
description: 用于优化按月/按日调度的 ETL SQL，或将 Apache DolphinScheduler SQL 中的硬编码日期（年/年月、YYYY-MM-DD / YYYYMMDD、日期与月份列表/区间）改写为基于 ${system.biz.date}（YYYYMMDD）的动态当期表达式（默认调度日期所在当月/当日）。面向 GaussDB(DWS)/PostgreSQL 兼容方言，日期参数化可用 CTE 或直接表达式，覆盖跨年跨月安全、性能重构与验收校验。
agent_created: true
---

# DolphinScheduler SQL ETL 优化与日期参数化

## 1. 适用场景与触发条件

对按月/按日（及周/季/年）调度的 ETL SQL：① 在保持业务口径与结果一致的前提下优化性能；② 把硬编码日期改为基于 `${system.biz.date}`（`YYYYMMDD`）的动态表达式，默认取**调度日期所在周期**（月=当月、日=当日），兼容跨年/跨月/跨日。方言：GaussDB(DWS)/OpenGauss/PostgreSQL（`to_char`、`to_date`、`date_trunc`、`interval`、`extract`、`nvl`、`grouping sets`、`string_agg`）。

**触发**：SQL 含以下任一硬编码日期或慢 SQL 特征：
- 年/年月：`'202610'`、`'2026'`、`'2026Y0010'`、`'2026-01'` 至 `'2026-10'` 列表；
- 日期/日键：`'2026-11-01'`、`'20261101'`、`date '2026-11-01'`、`'2026-11-01 00:00:00'`、`in ('2026-11-01',…)`、`between '2026-11-01' and '2026-11-30'`；
- 日期转换：`substr(qsrq,1,10)`、`to_char(dt,'YYYYMM')`、`to_date('20261001','YYYYMMDD')`、`extract(year/month/day from col)`；
- 慢 SQL：多余 join、重复扫描、物理中间表、未下推过滤、可用 `GROUPING SETS` 一次产出明细与合计。

**不适用**：自定义财年/周起始日（先由业务明确口径再参数化）；需动态改表名/字段名的跨年版本切换（参数无法替换标识符，保留原样并说明）。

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
2. `改造说明_<主题>.md`：日期口径与实现方式（`p` 列或直接表达式）、替换清单（`# | 原位置 | 原硬编码 | 替换表达式`）、性能优化点、疑似笔误/口径风险与待确认项、验收结果；
3. 对话总结：产物路径、关键替换表、关键风险（不重复粘贴 SQL）。

## 3. 日期参数化

**两种等价方式，由模型按场景选择（不强制 CTE，可混用）**：

| 方式 | 做法 | 适用 |
|---|---|---|
| A. `p` CTE | 语句前定义 `p` 声明目标周期日期列，正文引用 `p.<列>` | 多处复用、多格式输出、跨年核对、单条 `with … insert/select` |
| B. 直接表达式 | 不引入 CTE，在原位置直接写构造目标日期的表达式（3.5） | 仅 1~2 处、原 SQL 已有 `WITH` 不宜改、`delete`/独立语句/标量子查询等不便 `cross join p` 处 |

**选择原则**：参数化本身以最小改动为先（不重排 `WITH`/子查询、不增 join）；但若原 SQL **性能与可读性都较差**，允许按 §4 性能优化重构原 SQL（调整结构、合并扫描、改写 join 等），前提是**数据一致性**（结果集与口径不变）。多处复用或多格式 → A；少量或不便引用 `p` → B；原 SQL 已有 `WITH` 时把 `p` 并入最前（逗号衔接），不另起第二个 `WITH`。

**通用约束（A/B 均适用）**：
- **语义不变（数据一致）**：只替换日期值/表达式，不动无关的表名、字段、join、聚合、公式、别名、排序；除 §4 允许的性能/可读性重构外不做无关格式化；重构后结果集、口径与业务公式必须与原 SQL 一致。
- **位置准确**：逐处确认原硬编码所属列/表达式及用法（等值/区间/列表），替换后作用位置、列、比较语义不变。
- **格式/类型匹配**：产出格式与类型须与原字面量一致（`YYYYMM`、`YYYY`、`datatime` 如 `2026Y0010`、`YYYY-MM`、`YYYY-MM-DD`、`YYYYMMDD`、date/timestamp）；字符列给字符串，date/timestamp 列给日期或半开区间边界。
- **口径**：默认当期不偏移；仅显式要求上月/昨日才 `- interval '1 month'` / `- interval '1 day'`；未说明口径的历史脚本按当期处理并在说明中写明。

**基准日期**：月粒度 `m_start = date_trunc('month', to_date(${system.biz.date},'YYYYMMDD'))`，日粒度 `d_start = to_date(${system.biz.date},'YYYYMMDD')`。方式 A 下 `p` 列**按需声明**（只留正文引用列，`m_start`/`d_start` 仅作内层基日期不输出）；完整骨架见 §8。

### 3.1 月粒度列（方式 A，基 `m_start`）

| 列 | 表达式 | 含义 / 示例（默认当月） |
|---|---|---|
| `m_start` | `date_trunc('month', to_date(${system.biz.date},'YYYYMMDD'))` | 目标月首日；`202502xx→2025-02-01`、`202601xx→2026-01-01`；显式上月再 `- interval '1 month'` |
| `month_id` | `to_char(m_start,'YYYYMM')` | `YYYYMM`，对应 `month_id`/`pe_id`，如 `202502` |
| `fiscal_year` | `to_char(m_start,'YYYY')` | 目标年 `YYYY`，如 `2025` |
| `datatime_cur` | `to_char(m_start,'YYYY')\|\|'Y'\|\|lpad(to_char(m_start,'MM'),4,'0')` | 当前 `datatime`，如 `2026Y0010` |
| `datatime_last` | `to_char(m_start - interval '1 year','YYYY')\|\|'Y0012'` | 上年年末 `datatime`，如 `2025Y0012` |
| `last_month_id` | `to_char(m_start - interval '1 year','YYYY')\|\|'12'` | 上年年末 `month_id`，如 `202512` |
| `cur_start` / `cur_end` | `to_char(m_start,'YYYY')\|\|'-01-01'` / `to_char(m_start + interval '1 month','YYYY-MM-DD')` | 目标年年初 / 次月 1 日，`qsrq` 半开区间 `[cur_start, cur_end)`（含 1 月至目标月） |
| `last_start` / `last_end` | `to_char(m_start - interval '1 year','YYYY')\|\|'-01-01'` / `to_char(m_start + interval '1 month' - interval '1 year','YYYY-MM-DD')` | 上年年初 / 上年同期次月 1 日 |

> 显式「上一自然月」：内层 `m_start` 改为 `date_trunc('month', to_date(${system.biz.date},'YYYYMMDD')) - interval '1 month'`，其余不变。
> 声明规则：每列正文至少引用一次，交付前删未引用列；仅用于说明核对的不声明；新增列在表后说明。

**跨年自检（默认当月）**：

| `${system.biz.date}` | `month_id` | `fiscal_year` | `last_month_id` | `datatime_cur` |
|---|---|---|---|---|
| `20250215` | `202502` | `2025` | `202412` | `2025Y0002` |
| `20260115` | `202601` | `2026` | `202512` | `2026Y0001` |
| `20261101` | `202611` | `2026` | `202512` | `2026Y0011` |
| `20261215` | `202612` | `2026` | `202512` | `2026Y0012` |

### 3.2 日粒度列（方式 A，基 `d_start`）

`${system.biz.date}` 是 `YYYYMMDD` 文本，须先 `to_date(...,'YYYYMMDD')` 转日期再运算；输出按列类型用 `to_char` 或保留 date/timestamp。默认当日不偏移。

| 列 | 表达式 | 用途 / 示例（`${system.biz.date}=20261101`） |
|---|---|---|
| `d_start` | `to_date(${system.biz.date},'YYYYMMDD')` | 目标日 date；显式昨日 `- interval '1 day'` → `2026-10-31` |
| `biz_date` | `to_char(d_start,'YYYY-MM-DD')` | 字符列 `YYYY-MM-DD`，`2026-11-01` |
| `day_id` | `to_char(d_start,'YYYYMMDD')` | 日键 `20261101` |
| `day_end` | `to_char(d_start + interval '1 day','YYYY-MM-DD')` | 次日，半开区间终点 `2026-11-02` |
| `day_ts_start` | `to_timestamp(${system.biz.date},'YYYYMMDD')` | timestamp 列 `ts >= start and ts < start + interval '1 day'` |
| `month_start` / `month_end` | `date_trunc('month', d_start)` / `+ interval '1 month'` | date/timestamp 当月半开区间 |
| `month_start_char` / `month_end_char` | `to_char(date_trunc('month', d_start),'YYYY-MM-DD')` / `to_char(date_trunc('month', d_start) + interval '1 month','YYYY-MM-DD')` | 字符列当月半开区间 |
| `year_id` / `year_start` / `year_end` | `to_char(date_trunc('year', d_start),'YYYY')` / `date_trunc('year', d_start)` / `+ interval '1 year'` | 年取值与年度区间 |
| `week_start` / `week_end` | `date_trunc('week', d_start)` / `+ interval '7 days'` | 周区间（`week` 以周一为起点） |
| `quarter_start` / `quarter_end` | `date_trunc('quarter', d_start)` / `+ interval '3 months'` | 季度半开区间 |
| `last_year_day` / `last_month_day` | `to_char(d_start - interval '1 year','YYYY-MM-DD')` / `to_char(d_start - interval '1 month','YYYY-MM-DD')` | 上年同日（`2/29→2/28`）/ 上月同日（月末 `3/31→2/28`，需业务确认） |

> 正文需 date 类型边界（`dt >= p.d_start`）时，把 `d_start`/`month_start`/`month_end` 加入 `p`；未用到的不加。

### 3.3 日期格式转换速查

| 源 → 目标 | 表达式 |
|---|---|
| `YYYYMMDD` 参数/字符串 → date | `to_date(${system.biz.date},'YYYYMMDD')` / `to_date('20261101','YYYYMMDD')` |
| `YYYY-MM-DD` 字符串 → date | `to_date('2026-11-01','YYYY-MM-DD')` |
| date/timestamp → `YYYY-MM-DD` / `YYYYMMDD` / `YYYYMM` / `YYYY` | `to_char(dt,'YYYY-MM-DD')` / `'YYYYMMDD'` / `'YYYYMM'` / `'YYYY'` |
| date/timestamp → 年/月/日数值 | `extract(year/month/day from dt)` |
| 字符 `YYYY-MM-DD` → 月首日/月键 | `date_trunc('month', to_date(dt,'YYYY-MM-DD'))` / `to_char(…,'YYYYMM')` |
| 月键 `YYYYMM` → 月首日/次月首日 | `to_date(month_id\|\|'01','YYYYMMDD')` / `+ interval '1 month'` |
| 字符 `YYYY-MM-DD` → `YYYYMMDD` | `to_char(to_date(s,'YYYY-MM-DD'),'YYYYMMDD')` |
| 字符列比较 | 用 `to_char` 结果比较，不 `cast` 成 date（避免隐式转换/索引失效） |
| date/timestamp 列比较 | 用 `to_date` 日期边界比较 |

### 3.4 替换规则（按目标列类型，表中 `p.<列>` 为方式 A 写法）

| 原硬编码形态 | 替换为 |
|---|---|
| 字符列 `dt = '2026-11-01'`（`YYYY-MM-DD`） | `p.biz_date` |
| 字符列 `dt = '20261101'`（`YYYYMMDD`） | `p.day_id` |
| date/timestamp 列 `dt = '2026-11-01'` | `dt >= p.d_start and dt < p.d_start + interval '1 day'` |
| `dt in ('2026-11-01',…,'2026-11-07')` | `dt >= p.d_start and dt < p.d_start + interval '7 days'`；不连续枚举保留 `in (…)` 逐日列出 |
| `dt between '2026-11-01' and '2026-11-30'`（整月） | date 列 `dt >= p.month_start and dt < p.month_end`；字符列 `to_char` 包装边界；单日用 `[d_start, d_start+1 day)` |
| `substr(qsrq,1,10) = '2026-11-01'` | `qsrq >= p.biz_date and qsrq < p.day_end` |
| `substr(qsrq,1,10) in ('2026-11-01',…)` | `qsrq >= p.month_start_char and qsrq < p.month_end_char` |
| `substr(qsrq,1,7) = '2026-11'` / `to_char(qsrq,'YYYYMM')='202611'` | `p.month_id` |
| `substr(qsrq,1,7) in ('2026-01',…,'2026-10')` / 上年同期 `('2025-01',…,'2025-10')` | `qsrq >= p.cur_start and qsrq < p.cur_end` / `qsrq >= p.last_start and qsrq < p.last_end` |
| `substr(qsrq,1,4) = '2026'` | `substr(qsrq,1,4) = p.fiscal_year` |
| `month_id = '202610'` / `'202512'` / `pe_id = '202610'`（或上月动态写法） | `p.month_id` / `p.last_month_id`；上月动态写法按当月口径改写并标注差异 |
| `month_id in ('202512','202610')` | `month_id in (p.last_month_id, p.month_id)` |
| `fiscal_year = '2026'` / `datatime = '2026Y0010'` / `'2025Y0012'` | `p.fiscal_year` / `p.datatime_cur` / `p.datatime_last` |
| `extract(year from dt) = 2026` | `extract(year from dt) = extract(year from p.d_start)`（`p` 需 `cross join` 或标量子查询） |
| `select '2026-11-01'::date` / `date '2026-11-01'` | `p.d_start` |
| 固定区间 `qsrq >= '2026-01-01' and qsrq < '2026-02-01'` | 当月口径 `p.month_start_char` / `p.month_end_char`（date 列 `p.month_start` / `p.month_end`） |
| 子查询内引用 `p` | 子查询 `from` 加 `cross join p` |

**类型一致性**：比较符两侧必须同类型；字符列不做 `dt::date = p.d_start`（失去分区裁剪），date 列不做 `to_char(dt,'YYYY-MM-DD') = p.biz_date`（索引失效）；区间一律半开 `>= start and < end`，不用 `between … '23:59:59'`（漏毫秒/触发类型转换）。

> 方式 B 把 `p.<列>` 换成 3.5 对应格式的表达式（如 `p.month_id` → `to_char(date_trunc('month', to_date(${system.biz.date},'YYYYMMDD')),'YYYYMM')`）。

### 3.5 方式 B：直接表达式（不引入 CTE）

记 `D = to_date(${system.biz.date},'YYYYMMDD')`、`M = date_trunc('month', D)`（仅为本文简写，SQL 中须展开）。示例 `${system.biz.date}=20261015`：

| 目标 / 用途 | 直接表达式 | 示例结果 |
|---|---|---|
| 月键 `YYYYMM`（`month_id`/`pe_id`） | `to_char(M,'YYYYMM')` | `202610` |
| 年 `YYYY`（`fiscal_year`） | `to_char(M,'YYYY')` | `2026` |
| 当前 `datatime` | `to_char(M,'YYYY') \|\| 'Y' \|\| lpad(to_char(M,'MM'),4,'0')` | `2026Y0010` |
| 上年年末 `month_id` / `datatime` | `to_char(M - interval '1 year','YYYY') \|\| '12'` / `to_char(M - interval '1 year','YYYY') \|\| 'Y0012'` | `202512` / `2025Y0012` |
| 日期 `YYYY-MM-DD` / 次日 | `to_char(D,'YYYY-MM-DD')` / `to_char(D + interval '1 day','YYYY-MM-DD')` | `2026-10-15` / `2026-10-16` |
| 日键 `YYYYMMDD` | `${system.biz.date}`（已是 `YYYYMMDD` 文本，仅用于字符比较）或 `to_char(D,'YYYYMMDD')` | `20261015` |
| date 列当日区间 | `dt >= D and dt < D + interval '1 day'` | — |
| 当月首日 / 次月首日 | `M` / `M + interval '1 month'` | `2026-10-01` / `2026-11-01` |

> 同一长表达式多处复用时改用方式 A，避免重复书写与口径漂移。

## 4. 核心流程

1. **盘点**：按 §1 触发特征与 §3.4 表逐段定位日期上下文（含 `delete … where`）；记录原位置、原字面量、目标列类型，形成替换清单。已用 `${system.biz.date}` 的片段：语义正确则保留并注明「已动态化，不改动」；若为上月/昨日偏移而默认口径为当期，按 §3.4 改写并标注差异。
2. **参数化**：按 §3 选方式 A/B 并替换，逐处核对位置与格式/类型。
3. **性能优化**（保持结果集与口径一致；原 SQL 性能与可读性都差时允许较大幅度改写结构，但以数据一致性为前提）：
   - **去物理中间表**：`drop/create table xxx_01` 多步写入改为单条 `WITH … INSERT INTO 目标表 SELECT …`（`WITH` 须在 `INSERT INTO` 前）；公共子集用 CTE。
   - **合并重复扫描**：当年+上年同期用一次扫描 + `sum(case when … then … else 0 end)`；明细+合计用 `group by grouping sets ((dim1,dim2),())` + `grouping(col)=1`；union 分支微差可在同一 CTE 分算多套列，但须保留舍入、空值、`zfye=0` 等差异。
   - **清无用 join**：`left join` 表后续不引用且不影响行数可删；聚合路径可能放大行数时须保留或改等价分组/去重。
   - **left join 改 inner join**：WHERE 已对右表 `is not null`/等值过滤使左连接退化时改内连接并下推过滤。
   - **过滤前置与分区裁剪**：先用 `month_id`/`fiscal_year`/`datatime`/`bblx`/日期列过滤驱动表；`IN (列表)` 改半开区间；过滤后公共子集下沉 CTE。
   - **不用物理临时表替代 CTE**；用户要求「尽量不用中间表」时输出单条语句（`delete` + `with … insert` 除外，沿用原清月逻辑）。
4. **校验**：括号/引号/`CASE/END` 配对、分号处括号深度 0；无目标日期字面量残留（保留的 `2026`/`2025` 仅限表名/字段/注释/业务名）；`WITH` 位置、`union all` 列数与顺序、`GROUP BY` 含所有非聚合 `p` 列（方式 A）；类型/边界/格式串匹配，区间半开；报错查 §7，交付前过 §6。

## 5. 关键约束

1. **结果等价与数据一致优先**：公式、口径、字段顺序、别名、`DISTINCT`、`UNION ALL`、`NVL`/NULL、舍入顺序（先 round 后除 vs 先除后 round 照抄）、重复行处理不变；原 SQL 性能与可读性均差时允许重构其结构与写法，但结果集必须与原 SQL 一致。
2. **只参数化日期值**：不动态替换表名/字段名（如 `ods_tybb_qykb2026qybb_d`）；跨年度需同步调整表/字段版本。
3. **默认当期、跨期安全**：默认不偏移，仅显式上月/昨日才 `- interval`；跨期用 `interval` 而非字符串减 1；区间半开，不用 `between … '23:59:59'`。
4. **GaussDB/OpenGauss 语法**：`WITH` 在 `INSERT INTO` 前；聚合中 `p.fiscal_year`/`p.month_id` 进 `GROUP BY` 或包聚合；`GROUPING SETS`/`grouping()` 需版本支持。
5. **中间表用 CTE 替代**：仅在用户明确允许时保留物理中间表并说明清理方案；日期参数化方式见 §3，不强制 CTE。
6. **不静默修复疑似缺陷**：月份/日期列表笔误（如 2025 列表写 `'2026-09'`、漏日/错年）或口径异常，须列原值、疑似正确值与影响；动态区间若顺带修正，告知差异并让业务确认是否加排除条件。
7. **只读环境安全**：不得通过只读连接执行写操作；只交付 SQL 文本与验证 SELECT，写入由有权限通道执行。
8. **保留已动态化片段**：原脚本 `${system.biz.date}` 的 `bb`/`pe_id` 片段除非冲突否则原样保留并注明。
9. **日期转换显式、类型一致**：必须先 `to_date(...,'YYYYMMDD')` 再 `to_char`/`date_trunc`/`extract`/`+ interval`；比较两侧同类型，必要时同时提供字符与日期边界（A 放 `p`，B 写表达式）。
10. **方式 A/B 均可，但须满足 §3 通用约束**（语义不变、位置准确、格式匹配、无关改动最小）。

## 6. 验收要点

- [ ] 硬编码已替换，日期表达式在样例取值正确：当月 `202502xx→202502`、`202601xx→202601`；当日 `20261101→2026-11-01/day_id=20261101/day_end=2026-11-02`；跨年 `20260101` 显式昨日 `2025-12-31`；显式上月 `202502xx→202501`、`202601xx→202512`。
- [ ] 转换样例正确；列表/区间已改半开且无 `between … 23:59:59`；字符列与日期列比较类型一致。
- [ ] 业务公式、`ROUND` 顺序/位数、`NVL`、`DISTINCT`、`UNION ALL` 列顺序、`WHERE` 阈值与 NULL 处理不变；若重构了原 SQL，结果集与原 SQL 一致。
- [ ] 无物理中间表（或经同意保留），`WITH … INSERT INTO … SELECT` 顺序正确；重复扫描/无用 join 已清理且不改变行数与聚合。
- [ ] 方式 A：`p` 仅声明实际引用列且不触发 GROUP BY 报错；方式 B：未引入多余 CTE/join，替换位置与格式/类型正确。
- [ ] 交付物齐备（`.sql` + 改造说明）；目标库执行成功，或只读环境给出可执行的 `EXPLAIN`/`SELECT` 验证建议。

## 7. 常见错误与修复

| 报错/现象 | 原因 | 修复 |
|---|---|---|
| `syntax error at end of input` | `WITH` 写在 `INSERT INTO` 后，或括号/引号未配平 | 改 `WITH … INSERT INTO … SELECT`；查括号、单引号、`CASE/END` |
| `insert into … with …` 报错 | GaussDB/OpenGauss 不支持该顺序 | `WITH` 移到 `INSERT INTO` 前 |
| `column "p.fiscal_year" must appear in GROUP BY …` | （方式 A）聚合查询 SELECT 了未分组的 `p` 列 | `GROUP BY` 追加（`p` 仅一行，不改变分组结果） |
| 月份误取上月 / 日粒度少算多算一天 | 默认口径误加 `- interval '1 month'` / `'1 day'` | 默认当期不偏移，仅显式要求时再减 |
| `qsrq` 月份列表漏月/错年；动态区间后某月结果不一致 | 手写枚举笔误，或原脚本有业务排除项 | 改 `cur_start/cur_end` 或 `last_start/last_end` 半开区间；不擅自假设，列出差异交业务确认 |
| `operator does not exist: date >= character varying` / `invalid input syntax for type date` | 日期列与字符边界混比，或格式串与字面量不匹配 | 字符列用字符串边界、date/timestamp 用日期边界；`to_date` 格式对号 |
| 漏掉当天末尾数据 | 用 `between …` 或 `<=` 比较 timestamp | 半开 `dt >= p.d_start and dt < p.d_start + interval '1 day'` |
| 周/月/年边界错位 | `date_trunc('week')` 默认周一起点；`d - interval '1 month'` 月末溢出 | 周日起点 `date_trunc('week', d + interval '1 day') - interval '1 day'`；上月末 `date_trunc('month', d) - interval '1 day'` |

## 8. 最小可用 SQL 骨架

> 以下月/日骨架为方式 A（`p` CTE）；方式 B 见 3.5 与本节末示例。`p` 只列实际用到的列，其余按 3.1 补列。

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

**日粒度**：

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

**方式 B（直接表达式，无 CTE）示例**：

```sql
delete from schema.target_table
where month_id = to_char(date_trunc('month', to_date(${system.biz.date}, 'YYYYMMDD')), 'YYYYMM');

insert into schema.target_table
select ...
from schema.source_table t
where t.month_id = to_char(date_trunc('month', to_date(${system.biz.date}, 'YYYYMMDD')), 'YYYYMM')
  and t.fiscal_year = to_char(date_trunc('month', to_date(${system.biz.date}, 'YYYYMMDD')), 'YYYY');
```
