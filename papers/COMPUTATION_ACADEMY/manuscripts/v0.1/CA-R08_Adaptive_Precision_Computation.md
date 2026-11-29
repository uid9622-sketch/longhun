<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 自适应精度计算（Adaptive Precision Computation）

- research_id: `CA-R08`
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
- hypothesis_result: CONDITIONAL_SUPPORT_ON_ERROR_ONLY — max_abs_error=8.345e-09；float32 时延更慢 speedup=0.729 → 加速 REJECTED；ENERGY/GPU=UNKNOWN
- measured_speedup(baseline/optimized): `0.729240`
- PRIMARY 实验: `EXP-CA-R3-E06-QUANT`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: F13 float32 相对 float64 的 max_abs_error 有界
- 未覆盖/未测: []

- 精度结论附: 仅测试向量上的 max_abs_error；**不声称**省时/ENERGY

## Abstract

本文在 LONGHUN 本地资产上，对「自适应精度计算」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：统一高精度导致能耗与时延浪费

待验证假设：在 LONGHUN 本地资产上，自适应精度计算 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：混合精度 AMP；量化推理；自适应精度数值分析

局限：精度损失需误差界；审计场景忌静默降精

参考文献：

- https://arxiv.org/abs/1710.03740
- https://en.wikipedia.org/wiki/Quantization_(signal_processing)

## 3. Method

### 3.1 数学表达

精度域 D_hi⊃D_lo；误差 ‖Φ_hi(x)-Φ_lo(x)‖≤ε(x)。

### 3.2 算法设计

F13 float64 vs float32。

- 基线：float64 F13
- 优化：float32 F13

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R3-E06-QUANT

- 算法: F13 float64 vs float32
- 基线时延: 0.0039870000036899
- 优化时延: 0.005467333001433872
- 准确率分类: {"classification": "APPROXIMATE_vs_EXACT", "max_abs_error": 8.345443697210797e-09, "rule": "量化近似分账，不与精确混报"}
- result_hash: `d9b346458df874be08d4e0b1e532abec553e7fbd16851092e59fc6e81c714437`
- energy/gpu: UNKNOWN/UNKNOWN



## 5. Results

```json
{
  "decision": "CONDITIONAL_PASS",
  "hypothesis_result": "CONDITIONAL_SUPPORT — 近似路径；max_abs_error 已记账，审计场景勿静默降精",
  "metrics": [
    {
      "experiment_id": "EXP-CA-R3-E06-QUANT",
      "baseline_time_s": 0.0039870000036899,
      "optimized_time_s": 0.005467333001433872,
      "baseline_cpu_s": 0.0039869999999999906,
      "optimized_cpu_s": 0.005188999999999999,
      "accuracy": {
        "classification": "APPROXIMATE_vs_EXACT",
        "max_abs_error": 8.345443697210797e-09,
        "rule": "量化近似分账，不与精确混报"
      },
      "result_hash": "d9b346458df874be08d4e0b1e532abec553e7fbd16851092e59fc6e81c714437",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    }
  ],
  "missing_experiments": [],
  "originality_claim": "FORBIDDEN",
  "note": "研究小结基于本地已执行对照实验；非论文级完备研究",
  "finished_at": "2026-11-29T14:02:04.089996+08:00"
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
- Study JSON: `research/CA-R08.json`
- generated_at: 2026-11-29T14:04:29.081482+08:00
