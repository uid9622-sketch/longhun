<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 知识图谱剪枝（Knowledge Graph Pruning）

- research_id: `CA-R05`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-FINALE-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- OWNER: UID9622
- 状态: **CONDITIONAL_FAIL** / 决策 **CONDITIONAL_FAIL**（Notion Status=EXECUTED 仅映射「已执行」）
- 原创声明: **FORBIDDEN**（先验工作存在；本文为 LONGHUN 本地适配实证，不主张新颖性专利）


## 0. Audit Errata（2026-11-29 · Notion 盘点整改）

- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-AUDIT-REMEDIATE-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- **状态口径**: Notion 任务库 `Status=EXECUTED` 只表示「已执行/已落页」，**不等于通过**。本页 `local_decision` 才是验收结论。
- **实验归属**: 见 `reports/EXPERIMENT_OWNERSHIP.json`（PRIMARY vs CITED，禁止一份结果双报主证）。
- **证据**: 本地 `15_LABS/计算科学学院_001/experiments/` + `EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_*`；任务库 evidence 字段指向整改索引页。

### 本篇整改要点

- local_decision: **CONDITIONAL_FAIL**
- hypothesis_result: SPLIT — 剪枝改变工作集(500→390)，不得宣称等价；本机时延变慢 speedup=0.673 → 加速 REJECTED；ε/图损失未形式化
- measured_speedup(baseline/optimized): `0.673171`
- PRIMARY 实验: `EXP-CA-R3-E03-PRUNING`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_FAIL**
- 收窄范围: 工作集剪枝改变结果集合的演示（非等价优化）
- 未覆盖/未测: []

- 禁止宣称: 等价优化 / 无损剪枝；ε **NOT_DEFINED** → 维持 CONDITIONAL_FAIL

## Abstract

本文在 LONGHUN 本地资产上，对「知识图谱剪枝」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：关系图膨胀导致检索与审计成本上升

待验证假设：在 LONGHUN 本地资产上，知识图谱剪枝 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：子图剪枝 link prediction；PTDNet 拓扑去噪；网络稀疏化集成

局限：过度剪枝损害召回；需任务相关保留

参考文献：

- https://doi.org/10.1145/3366423.3380043
- https://users.cs.fiu.edu/~dluo/papers/wsdm21/html/main.html
- https://doi.org/10.1109/icdm.2015.91

## 3. Method

### 3.1 数学表达

图 G=(V,E)→G'=(V,E'), |E'|<<|E|，任务损失 L(G')-L(G)≤ε。

### 3.2 算法设计

数字根闸门剪枝工作集；稀疏 matvec 跳过零元。

- 基线：全量求值 / 稠密乘
- 优化：剪枝子集 / CSR 风格稀疏乘

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R3-E03-PRUNING

- 算法: dr_gate pruning vs full eval
- 基线时延: 0.0022810409936937504
- 优化时延: 0.0033885000011650845
- 准确率分类: {"classification": "SEMANTIC_SUBSET_NOT_EQUIVALENT", "rule": "剪枝改变工作集；不得宣称与全量结果集合相同", "full_count": 500, "pruned_count": 390}
- result_hash: `64c1923d10a4b45931d58b7da74fd489542b94956ac83ee86813d7b28f728bc8`
- energy/gpu: UNKNOWN/UNKNOWN
### EXP-CA-R3-E04-SPARSE

- 算法: dense vs sparse matvec
- 基线时延: 0.007273458002600819
- 优化时延: 0.023834042003727518
- 准确率分类: "EXACT_MATCH"
- result_hash: `3f5b86e20c0ae53bba0f80d02fad3e034568dc1c8289d22c35c9f1aec0535449`
- energy/gpu: UNKNOWN/UNKNOWN



## 5. Results

```json
{
  "decision": "CONDITIONAL_FAIL",
  "hypothesis_result": "CONDITIONAL_SUPPORT — 稀疏精确匹配；剪枝改变结果集合(SEMANTIC_SUBSET)，不可混报",
  "metrics": [
    {
      "experiment_id": "EXP-CA-R3-E03-PRUNING",
      "baseline_time_s": 0.0022810409936937504,
      "optimized_time_s": 0.0033885000011650845,
      "baseline_cpu_s": 0.0022810000000000052,
      "optimized_cpu_s": 0.003389000000000003,
      "accuracy": {
        "classification": "SEMANTIC_SUBSET_NOT_EQUIVALENT",
        "rule": "剪枝改变工作集；不得宣称与全量结果集合相同",
        "full_count": 500,
        "pruned_count": 390
      },
      "result_hash": "64c1923d10a4b45931d58b7da74fd489542b94956ac83ee86813d7b28f728bc8",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    },
    {
      "experiment_id": "EXP-CA-R3-E04-SPARSE",
      "baseline_time_s": 0.007273458002600819,
      "optimized_time_s": 0.023834042003727518,
      "baseline_cpu_s": 0.007274000000000003,
      "optimized_cpu_s": 0.023833999999999994,
      "accuracy": "EXACT_MATCH",
      "result_hash": "3f5b86e20c0ae53bba0f80d02fad3e034568dc1c8289d22c35c9f1aec0535449",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    }
  ],
  "missing_experiments": [],
  "originality_claim": "FORBIDDEN",
  "note": "研究小结基于本地已执行对照实验；非论文级完备研究",
  "finished_at": "2026-11-29T14:02:04.089174+08:00"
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

决策：**CONDITIONAL_FAIL**（不等价 + 加速驳回）。后续：扩大真实任务负载、补 ENERGY 计量、将预测器接入调度器（R01/R03）做闭环。

## Appendix · Reproducibility

- Lab: `15_LABS/计算科学学院_001/`
- Evidence: `LOCAL:longhun-ide/EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_FINALE_20261129`
- Study JSON: `research/CA-R05.json`
- generated_at: 2026-11-29T14:04:29.080393+08:00
