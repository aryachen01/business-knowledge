# Sales Forecast Model ADR Log

> Scope: 仅记录销售预测模型相关业务决策（非工程实现细节）。

## ADR-001 预测与备货主链路
- Date: 2026-05-29
- Context: 需要统一销量预测与备货策略流程。
- Decision: 采用“周级销量预测 -> 物流拆分 -> fulfilment unit 备货建议”。
- Impact: 模型和仿真都需按统一业务层级与时间口径实现。

## ADR-002 销量预测建模粒度：MA 合并建模
- Date: 2026-06-01
- Context: 按 MA × HFB 分别建模时，部分小 MA 样本量不足（N<500 占 8%），且不同 MA 销量模式趋同。
- Decision: 所有 MA 数据合并入同一个 HFB 级模型训练；MA 作为样本区分维度（特征列），不作为模型分组键。
- Alternatives: 为每个 MA 单独训练模型（样本量不足，过拟合风险高）。
- Impact: 模型数量从 634 降至 18（按 HFB）；小 MA 预测依赖模型对 MA 特征的泛化能力；MA 特征工程方案需明确（见 business_docs/sales_forecast/modeling_approach.md）。

## 模板
- Date:
- Context:
- Decision:
- Alternatives:
- Impact:
