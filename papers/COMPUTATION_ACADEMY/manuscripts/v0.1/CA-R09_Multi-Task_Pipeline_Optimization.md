<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 多任务流水线优化（Multi-Task Pipeline Optimization）

- research_id: `CA-R09`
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
- hypothesis_result: CONDITIONAL_SUPPORT — E05 批归一 EXACT_MATCH 且加速；完整多阶段流水线未建；E11 SJF 仅引用 R01 主证，流时间≠墙钟
- PRIMARY 实验: `EXP-CA-R3-E05-BATCH`
- CITED 实验（非主证）: `EXP-CA-R3-E11-SCHED`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: 批归一（E05）加速；SJF 仅引用 R01
- 未覆盖/未测: "完整多阶段流水线 NOT_BUILT"

- 完整多阶段流水线 **NOT_BUILT**；E11 仅 CITED

## Abstract

本文在 LONGHUN 本地资产上，对「多任务流水线优化」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：学习/实验/审计流水线排队与气泡未优化

待验证假设：在 LONGHUN 本地资产上，多任务流水线优化 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：GPipe / Pipeline parallelism；批处理与流水线气泡消除

局限：本地多任务审计流水线与 DNN pipeline 目标不同

参考文献：

- https://arxiv.org/abs/1811.06965
- https://en.wikipedia.org/wiki/Pipeline_(computing)

## 3. Method

### 3.1 数学表达

批大小 B 摊销启动成本；流水线阶段重叠使吞吐↑，气泡成本需模型化。

### 3.2 算法设计

逐行 F13 vs numpy 批归一；FIFO vs SJF 流水排队。

- 基线：python loop / FIFO
- 优化：batch normalize / SJF

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R3-E05-BATCH

- 算法: F13 loop vs numpy batch normalize
- 基线时延: 0.00041620800038799644
- 优化时延: 2.083400613628328e-05
- 准确率分类: "EXACT_MATCH"
- result_hash: `68e537a425b0791602da5882f43d703a52e1c12254b9d9a5c14d6dfbb474df93`
- energy/gpu: UNKNOWN/UNKNOWN
### EXP-CA-R3-E11-SCHED

- 算法: FIFO vs shortest-job-first flow-time
- 基线时延: 0.000919999998586718
- 优化时延: 0.002574334001110401
- 准确率分类: {"classification": "OBJECTIVE_COMPARISON", "fifo_flow": 205783, "sjf_flow": 137366, "rule": "调度目标不同，比的是流时间而非结果哈希相等"}
- result_hash: `f554e5bf6649368d3ceb49c784678dc4c6318ec01ee61f17a5d595e478d2f903`
- energy/gpu: UNKNOWN/UNKNOWN



## 5. Results

```json
{
  "decision": "CONDITIONAL_PASS",
  "hypothesis_result": "CONDITIONAL_SUPPORT — 批处理精确匹配加速；完整多阶段流水线未建",
  "metrics": [
    {
      "experiment_id": "EXP-CA-R3-E05-BATCH",
      "baseline_time_s": 0.00041620800038799644,
      "optimized_time_s": 2.083400613628328e-05,
      "baseline_cpu_s": 0.0004149999999999987,
      "optimized_cpu_s": 2.0999999999993246e-05,
      "accuracy": "EXACT_MATCH",
      "result_hash": "68e537a425b0791602da5882f43d703a52e1c12254b9d9a5c14d6dfbb474df93",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    },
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
    }
  ],
  "missing_experiments": [],
  "originality_claim": "FORBIDDEN",
  "note": "研究小结基于本地已执行对照实验；非论文级完备研究",
  "finished_at": "2026-11-29T14:02:04.090329+08:00"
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
- Study JSON: `research/CA-R09.json`
- generated_at: 2026-11-29T14:04:29.081897+08:00
