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

## ADR-003 Store 渠道 v10 vs v11 A/B 对比决策（阶段7）
- Date: 2026-06-26
- Context: Store 渠道已完成按 product_cluster 分批重跑（HOT_SELLER / STABLE_LOW / VOLATILE），需要基于 test split 指标决定默认模型版本。
- Decision: 默认采用 v11 作为 Store 渠道主版本；VOLATILE 的 accuracy_strict 小幅回落列为观察项，后续通过定向调参与监控兜底。
- Alternatives: 继续使用 v10 作为默认版本（但在 MAE 与 WAPE 上整体劣于 v11）。
- Impact:
	- HOT_SELLER：v11 相比 v10，MAE -14.42%，WAPE -3.43 pct-point，accuracy_strict +1.49 pct-point。
	- STABLE_LOW：v11 相比 v10，MAE -7.78%，WAPE -1.87 pct-point，accuracy_strict +0.07 pct-point。
	- VOLATILE：v11 相比 v10，MAE -9.24%，WAPE -4.06 pct-point，accuracy_strict -0.71 pct-point（观察项）。
	- OVERALL：v11 相比 v10，MAE -13.02%，WAPE -3.12 pct-point，accuracy_strict +0.26 pct-point。
	- 结论：在整体误差与稳健性口径下，v11 优于 v10，可进入后续多渠道（DTC/Tmall）同口径扩展验证。

## 模板
- Date:
- Context:
- Decision:
- Alternatives:
- Impact:
