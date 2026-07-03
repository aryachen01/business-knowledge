# Rolling N Week 通用处理说明

## 1. 目标与适用场景

本文档定义周度数据上 Rolling N Week 的统一计算口径，适用于以下场景：

- 已有周粒度事实表（例如商品 x 渠道 x 周）
- 希望按当前周回看前 N-1 个自然周做累计
- 某些周因为不在 in-range 或无销售而缺失，需要按 0 参与累计

典型例子：

- Rolling 4 Weeks（R4W）= 当前周 + 前 3 个自然周

## 2. 核心业务口径

### 2.1 口径定义

对任意输出周 `W`，Rolling N Week 的窗口定义为：

- 周集合 = `W-(N-1), ..., W-1, W`
- 若某商品在窗口内某周没有记录，则该周指标按 0 计入
- 输出维度与输入周度表保持一致（例如：basket_id_sk, market_area_no, sales_channel, week_no）

### 2.2 为什么不能直接用窗口函数 `ROWS BETWEEN`

如果直接使用：

```sql
SUM(metric) OVER (
  PARTITION BY key
  ORDER BY week
  ROWS BETWEEN N-1 PRECEDING AND CURRENT ROW
)
```

该写法取的是“前 N-1 行记录”，不是“前 N-1 个自然周”。

当中间自然周缺失时，会错误地跨过缺失周去取更早有数据的周，导致口径偏差。

## 3. 推荐实现方案（当前项目采用）

### 3.1 实现思路

- 先构建完整自然周映射，并对周编号重排 `week_rnk`
- 输出周作为 anchor（当前周）
- 用 `hist.week_rnk BETWEEN anchor.week_rnk-(N-1) AND anchor.week_rnk` 定义自然周窗口
- 将 anchor 与 hist 周集合后，再 LEFT JOIN 事实周表
- 缺失周通过 `COALESCE(metric, 0)` 自动补 0

### 3.2 关键优势

- 严格按自然周回看，不受中间缺失记录影响
- 跨年周连续性正确（例如 202552 -> 202601）
- 支持泛化到任意 N（R4W、R8W、R13W）

## 4. 参考 SQL 模板（BigQuery）

说明：以下为通用模板，示例输出 R4W。可将 `rolling_n` 改为任意 N。

```sql
DECLARE start_date DATE DEFAULT DATE_SUB(CURRENT_DATE(), INTERVAL 56 DAY);
DECLARE end_date   DATE DEFAULT CURRENT_DATE();
DECLARE rolling_n  INT64 DEFAULT 4;

WITH
-- 周历映射：向前扩展 N-1 周，保障窗口完整
week_map AS (
  SELECT
    ikea_week_no AS week_no,
    MIN(day_date) AS ikea_week_start_date,
    MAX(day_date) AS ikea_week_end_date,
    MAX(CASE WHEN day_date BETWEEN start_date AND end_date THEN 1 ELSE 0 END) AS is_target_week,
    DENSE_RANK() OVER (ORDER BY ikea_week_no ASC) AS week_rnk
  FROM ikea_da_dim.dim_calendar_holiday
  WHERE day_date BETWEEN DATE_SUB(start_date, INTERVAL 7 * (rolling_n - 1) DAY) AND end_date
  GROUP BY ikea_week_no
  HAVING COUNT(DISTINCT day_date) = 7
),

-- 输入周度数据（已按业务规则处理过 in-range）
weekly_data AS (
  SELECT
    w.basket_id_sk,
    w.market_area_no,
    w.sales_channel,
    w.week_no,
    m.week_rnk,
    w.item_qty,
    w.qty_ref,
    w.sales_amt,
    w.volume
  FROM `ikea_da_test.archen_ord_cn_weekly` w
  INNER JOIN week_map m
    ON w.week_no = m.week_no
  WHERE w.ikea_week_start_date BETWEEN DATE_SUB(start_date, INTERVAL 7 * (rolling_n - 1) DAY) AND end_date
),

-- 输出周 anchor（只保留目标窗口中的当前周）
anchor_rows AS (
  SELECT
    w.basket_id_sk,
    w.market_area_no,
    w.sales_channel,
    w.week_no,
    w.week_rnk
  FROM weekly_data w
  INNER JOIN week_map m
    ON w.week_no = m.week_no
   AND m.is_target_week = 1
),

-- Rolling N Week 聚合
rolling_base AS (
  SELECT
    a.basket_id_sk,
    a.market_area_no,
    a.sales_channel,
    a.week_no,
    SUM(COALESCE(w.item_qty, 0)) AS item_qty_rnw,
    SUM(COALESCE(w.qty_ref, 0)) AS qty_ref_rnw,
    SUM(COALESCE(w.sales_amt, 0)) AS sales_amt_rnw,
    SUM(COALESCE(w.volume, 0)) AS volume_rnw,
    MIN(hist.ikea_week_start_date) AS ikea_rn_start_date,
    MAX(hist.ikea_week_end_date) AS ikea_rn_end_date
  FROM anchor_rows a
  INNER JOIN week_map hist
    ON hist.week_rnk BETWEEN a.week_rnk - (rolling_n - 1) AND a.week_rnk
  LEFT JOIN weekly_data w
    ON w.basket_id_sk = a.basket_id_sk
   AND w.market_area_no = a.market_area_no
   AND w.sales_channel = a.sales_channel
   AND w.week_no = hist.week_no
  GROUP BY
    a.basket_id_sk,
    a.market_area_no,
    a.sales_channel,
    a.week_no
)
SELECT *
FROM rolling_base;
```

## 5. 现有项目脚本落地位置

当前项目的 step5 实现已采用上述思路，文件为：

- `ikeawork/01_ord_cn/step5_archen_ord_cn_r4w.script.sql`

## 6. 快速校验建议

建议至少做以下 QC：

- 主键唯一性：`(basket_id_sk, market_area_no, sales_channel, week_no)` 不重复
- 时间窗口正确性：每条记录窗口覆盖 N 个自然周（边界周允许不足 N）
- 缺失周补零验证：构造有缺失周样本，检查 rolling 结果仅累加存在周
- 跨年连续性验证：抽样检查 202552 -> 202601 的 rolling 窗口是否正确
