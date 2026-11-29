<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 不动点收敛检测（Fixed-Point Convergence Detection）

- research_id: `CA-R04`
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
- hypothesis_result: CONDITIONAL_SUPPORT_ON_EMPIRICAL_TOL_ONLY — 容差调整降低迭代次数属经验观察；Banach 条件未证明；不得把 E09 早停当作不动点定理验证
- PRIMARY 实验: `EXP-CA-R2-E09-EARLY-STOP-F29`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: 经验早停（tol）降低迭代次数的观察
- 未覆盖/未测: ["Banach 收缩系数 q 的实测/证明", "误差界推导", "不动点唯一性证明"]

- 理论状态: **UNPROVEN**（无 q、无误差界）；经验早停 ≠ Banach 保证

## Abstract

本文在 LONGHUN 本地资产上，对「不动点收敛检测」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：F29/F26 等迭代需可验证收敛判据与早停

待验证假设：在 LONGHUN 本地资产上，不动点收敛检测 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：Banach 压缩映射先验/后验误差界；Picard 迭代停机准则

局限：慢收敛时相邻差小≠误差小（Kahan）

参考文献：

- https://www.math.umd.edu/~petersd/466/fixedpointnew.pdf
- https://people.eecs.berkeley.edu/~wkahan/Math128/SlowIter.pdf

## 3. Method

### 3.1 数学表达

Banach：‖f(x)-f(y)‖≤q‖x-y‖, q<1；停机用后验界或 tol。x_{n+1}=f(x_n)→x*。

### 3.2 算法设计

F29 Picard 迭代；基线 tol=1e-15 vs 早停 tol=1e-6。

- 基线：F29_Banach不动点迭代(tol=1e-15)
- 优化：同算法 tol=1e-6

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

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
  "hypothesis_result": "CONDITIONAL_SUPPORT — 迭代 51→21，|err|≈9.5e-7；近似分账成立",
  "metrics": [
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
  "finished_at": "2026-11-29T14:02:04.088850+08:00"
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
- Study JSON: `research/CA-R04.json`
- generated_at: 2026-11-29T14:04:29.079994+08:00
