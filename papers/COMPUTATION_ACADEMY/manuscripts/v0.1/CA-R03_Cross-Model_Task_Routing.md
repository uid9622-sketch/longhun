<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 跨模型任务路由（Cross-Model Task Routing）

- research_id: `CA-R03`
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
- hypothesis_result: CONDITIONAL_SUPPORT — 阈值路由时延 speedup=7.64；结果为近似分账；阈值标定/错误回退未完备；与 R01 不重复计主证
- measured_speedup(baseline/optimized): `7.640488`
- PRIMARY 实验: `EXP-CA-R3-E12-ROUTE`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: 阈值捷径 vs 始终跑完整 F05 的近似路由微基准
- 未覆盖/未测: ["阈值标定规程", "错路由代价模型", "回退规则完备", "真实多模型路由拓扑"]

- 实测范围=阈值捷径 vs 完整 F05；阈值标定/回退 **INCOMPLETE**

## Abstract

本文在 LONGHUN 本地资产上，对「跨模型任务路由」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：本地多模型并存时缺少证据化路由与回退

待验证假设：在 LONGHUN 本地资产上，跨模型任务路由 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：MoE 稀疏门控；FrugalGPT/FrugalML 级联；LLM Router 调查

局限：云 API 成本模型≠本地主权多引擎；需证据化回退

参考文献：

- https://arxiv.org/abs/1701.06538
- https://arxiv.org/abs/2006.07512
- https://arxiv.org/abs/2603.04445

## 3. Method

### 3.1 数学表达

路由 r(x)→引擎 e∈E；期望代价 E[c(e,x)] 最小化，约束质量 q(e,x)≥τ 或记录近似。

### 3.2 算法设计

恒走昂贵 F05 vs |B_calc-B_ref|<ε 走廉价跳过。

- 基线：always_full F05
- 优化：threshold route

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R3-E12-ROUTE

- 算法: always F05 vs threshold route
- 基线时延: 0.0004711660003522411
- 优化时延: 6.166700040921569e-05
- 准确率分类: {"classification": "APPROXIMATE_ROUTE_vs_FULL", "rule": "廉价路由跳过完整审计时结果近似/简化，分账"}
- result_hash: `839fb04d9adefbd656ba8c0026c55d714a749439d3b9d335517d8ec74d226fe7`
- energy/gpu: UNKNOWN/UNKNOWN



## 5. Results

```json
{
  "decision": "CONDITIONAL_PASS",
  "hypothesis_result": "CONDITIONAL_SUPPORT — 平均算力下降；廉价路径为近似，禁止与全量审计混报",
  "metrics": [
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
    }
  ],
  "missing_experiments": [],
  "originality_claim": "FORBIDDEN",
  "note": "研究小结基于本地已执行对照实验；非论文级完备研究",
  "finished_at": "2026-11-29T14:02:04.088599+08:00"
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
- Study JSON: `research/CA-R03.json`
- generated_at: 2026-11-29T14:04:29.079646+08:00
