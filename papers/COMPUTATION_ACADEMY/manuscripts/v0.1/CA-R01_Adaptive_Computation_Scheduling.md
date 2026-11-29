<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 自适应计算调度（Adaptive Computation Scheduling）

- research_id: `CA-R01`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-FINALE-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- OWNER: UID9622
- 状态: **CONDITIONAL_PASS** / 决策 **CONDITIONAL_PASS**（Notion Status=EXECUTED 仅映射「已执行」）
- 原创声明: **FORBIDDEN**（先验工作存在；本文为 LONGHUN 本地适配实证，不主张新颖性专利）


## 0. Audit Errata（2026-11-29 · Notion 盘点整改）

- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-AUDIT-REMEDIATE-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- **状态口径**: Notion 任务库 `Status=EXECUTED` 只表示「已执行/已落页」，**不等于通过**。本页 `local_decision` 才是验收结论。
- **实验归属**: 见 `reports/EXPERIMENT_OWNERSHIP.json`（PRIMARY vs CITED，禁止一份结果双报主证）。
- **证据**: 本地 `15_LABS/计算科学学院_001/experiments/` + `EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_*`；任务库 evidence 字段指向整改索引页。

### 本篇整改要点

- local_decision: **CONDITIONAL_PASS**
- hypothesis_result: CONDITIONAL_SUPPORT — 流时间改善 33.2%；路由主证归 R03（E12 仅引用）；早停近似须分账
- PRIMARY 实验: `EXP-CA-R3-E11-SCHED`, `EXP-CA-R2-E09-EARLY-STOP-F29`
- CITED 实验（非主证）: `EXP-CA-R3-E12-ROUTE`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: {'metrics_split': {'flow_time': 'PRIMARY success metric for E11', 'wall_clock_execution_time': '实现开销，非调度目标', 'single_task_latency': '未单独作为主证'}, 'local_decision': 'CONDITIONAL_PASS', 'updated_at': '2026-11-29T14:44:11.567829+08:00', 'cursor_collab_id': '9d0827b1-9af8-499d-8680-67ff7e260b76', 'DNA': '#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622'}
- 未覆盖/未测: []

- 主指标=flow_time；墙钟 execution_time 非调度成功判据

## Abstract

本文在 LONGHUN 本地资产上，对「自适应计算调度」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：任务在多引擎/多精度间切换时缺少可复算调度策略

待验证假设：在 LONGHUN 本地资产上，自适应计算调度 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：DNN Early-Exit / DEE contextual bandits；AdaEE；EENet 自适应退出调度

局限：多面向神经网络层退出；LONGHUN 多引擎/多公式调度需另建证据链

参考文献：

- https://dl.acm.org/doi/10.1145/3459637.3482335
- https://doi.org/10.1109/icc45041.2023.10279243
- https://doi.org/10.1109/wacv57701.2024.00140

## 3. Method

### 3.1 数学表达

给定任务流 T={t_i} 与代价 c(t,π)，选策略 π*∈arg min_π Σ flow_time(t,π) s.t. 正确性约束 Acc(π)≥Acc_min 或声明近似界 ε。

### 3.2 算法设计

基线 FIFO；对照最短作业优先(SJF)；路径路由阈值；迭代早停 tol 作为退出调度。

- 基线：FIFO 调度 + 全量路径/紧 tol
- 优化：SJF + 阈值路由 + 早停

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R3-E11-SCHED

- 算法: FIFO vs shortest-job-first flow-time
- 基线时延: 0.000919999998586718
- 优化时延: 0.002574334001110401
- 准确率分类: {"classification": "OBJECTIVE_COMPARISON", "fifo_flow": 205783, "sjf_flow": 137366, "rule": "调度目标不同，比的是流时间而非结果哈希相等"}
- result_hash: `f554e5bf6649368d3ceb49c784678dc4c6318ec01ee61f17a5d595e478d2f903`
- energy/gpu: UNKNOWN/UNKNOWN
### EXP-CA-R3-E12-ROUTE

- 算法: always F05 vs threshold route
- 基线时延: 0.0004711660003522411
- 优化时延: 6.166700040921569e-05
- 准确率分类: {"classification": "APPROXIMATE_ROUTE_vs_FULL", "rule": "廉价路由跳过完整审计时结果近似/简化，分账"}
- result_hash: `839fb04d9adefbd656ba8c0026c55d714a749439d3b9d335517d8ec74d226fe7`
- energy/gpu: UNKNOWN/UNKNOWN
### EXP-CA-R2-E09-EARLY-STOP-F29

- 算法: F29_Banach不动点迭代
- 基线时延: 0.0003973749990109354
- 优化时延: 0.00017708400264382362
- 准确率分类: {"abs_error_vs_ref": 9.536743155180716e-07, "classification": "APPROXIMATE_vs_EXACT", "rule": "不得与精确结果混报；此处分账记录误差"}
- result_hash: `82cd9d09f014eea10a53ba6f2bcd1cb5e4a63071899568ee4093a4cb022cf58d`
- energy/gpu: UNKNOWN/UNKNOWN



## 5. Results

```json
{
  "decision": "CONDITIONAL_PASS",
  "hypothesis_result": "CONDITIONAL_SUPPORT — SJF 降低流时间；路由/早停降时延但属近似，须分账",
  "metrics": [
    {
      "experiment_id": "EXP-CA-R3-E11-SCHED",
      "baseline_time_s": 0.000919999998586718,
      "optimized_time_s": 0.002574334001110401,
      "baseline_cpu_s": 0.0009200000000000041,
      "optimized_cpu_s": 0.002575000000000008,
      "accuracy": {
        "classification": "OBJECTIVE_COMPARISON",
        "fifo_flow": 205783,
        "sjf_flow": 137366,
        "rule": "调度目标不同，比的是流时间而非结果哈希相等"
      },
      "result_hash": "f554e5bf6649368d3ceb49c784678dc4c6318ec01ee61f17a5d595e478d2f903",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    },
    {
      "experiment_id": "EXP-CA-R3-E12-ROUTE",
      "baseline_time_s": 0.0004711660003522411,
      "optimized_time_s": 6.166700040921569e-05,
      "baseline_cpu_s": 0.0004709999999999992,
      "optimized_cpu_s": 6.199999999999262e-05,
      "accuracy": {
        "classification": "APPROXIMATE_ROUTE_vs_FULL",
        "rule": "廉价路由跳过完整审计时结果近似/简化，分账"
      },
      "result_hash": "839fb04d9adefbd656ba8c0026c55d714a749439d3b9d335517d8ec74d226fe7",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    },
    {
      "experiment_id": "EXP-CA-R2-E09-EARLY-STOP-F29",
      "baseline_time_s": 0.0003973749990109354,
      "optimized_time_s": 0.00017708400264382362,
      "baseline_cpu_s": 0.0003979999999999956,
      "optimized_cpu_s": 0.0001769999999999966,
      "accuracy": {
        "abs_error_vs_ref": 9.536743155180716e-07,
        "classification": "APPROXIMATE_vs_EXACT",
        "rule": "不得与精确结果混报；此处分账记录误差"
      },
      "result_hash": "82cd9d09f014eea10a53ba6f2bcd1cb5e4a63071899568ee4093a4cb022cf58d",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    }
  ],
  "missing_experiments": [],
  "originality_claim": "FORBIDDEN",
  "note": "研究小结基于本地已执行对照实验；非论文级完备研究",
  "finished_at": "2026-11-29T14:02:04.087787+08:00"
}
```

## 6. Discussion

- 速度提升不等于算力节约；近似与精确必须分账。
- F02 真源保持三向量；`dr(0)` 冲突保持双侧分账。
- 本工作是工程实证与方法复现，**不是**对先验文献的新颖性宣告。

## 7. Limitations & Failure Conditions

失败条件：

- 正确性下降且无声明近似边界
- 无法复现
- 未完成先验检索即宣称原创

额外限制：单机、合成/微基准为主；ENERGY/GPU=UNKNOWN；跨硬件未验证。

## 8. Conclusion

决策：**CONDITIONAL_PASS**。后续：扩大真实任务负载、补 ENERGY 计量、将预测器接入调度器（R01/R03）做闭环。

## Appendix · Reproducibility

- Lab: `15_LABS/计算科学学院_001/`
- Evidence: `LOCAL:longhun-ide/EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_FINALE_20261129`
- Study JSON: `research/CA-R01.json`
- generated_at: 2026-11-29T14:04:29.078491+08:00
