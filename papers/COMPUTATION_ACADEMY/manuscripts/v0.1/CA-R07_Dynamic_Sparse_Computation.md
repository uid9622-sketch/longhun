<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 动态稀疏计算（Dynamic Sparse Computation）

- research_id: `CA-R07`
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
- hypothesis_result: SPLIT — 正确性 EXACT_MATCH；加速 REJECTED（sparse/dense=3.277× 更慢，speedup=0.305）；动态重构成本未测；5×5 微基准不能外推 CSR 大图
- measured_speedup(baseline/optimized): `0.305171`
- PRIMARY 实验: `EXP-CA-R3-E04-SPARSE`

### 稀疏尺度补测（诚实）

```json
{
  "DNA": "#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-AUDIT-REMEDIATE-UID9622",
  "CONFIRM": "#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z",
  "probe": "python_list_sparse_vs_dense",
  "rows": [
    {
      "n": 5,
      "density": 0.4,
      "nnz": 10,
      "dense_s": 1.7499987734481692e-06,
      "sparse_s": 6.659975042566657e-07,
      "speedup_dense_over_sparse": 2.6276356326610877,
      "exact_match": true
    },
    {
      "n": 32,
      "density": 0.05,
      "nnz": 66,
      "dense_s": 3.0417002562899143e-05,
      "sparse_s": 1.957996573764831e-06,
      "speedup_dense_over_sparse": 15.534757808290443,
      "exact_match": true
    },
    {
      "n": 64,
      "density": 0.02,
      "nnz": 91,
      "dense_s": 0.0001155420031864196,
      "sparse_s": 4.209003236610442e-06,
      "speedup_dense_over_sparse": 27.451155699150014,
      "exact_match": true
    },
    {
      "n": 128,
      "density": 0.01,
      "nnz": 174,
      "dense_s": 0.00040066599467536435,
      "sparse_s": 5.166999471839517e-06,
      "speedup_dense_over_sparse": 77.54326216966346,
      "exact_match": true
    }
  ],
  "sparse_faster_regimes": [
    {
      "n": 5,
      "density": 0.4,
      "nnz": 10,
      "dense_s": 1.7499987734481692e-06,
      "sparse_s": 6.659975042566657e-07,
      "speedup_dense_over_sparse": 2.6276356326610877,
      "exact_match": true
    },
    {
      "n": 32,
      "density": 0.05,
      "nnz": 66,
      "dense_s": 3.0417002562899143e-05,
      "sparse_s": 1.957996573764831e-06,
      "speedup_dense_over_sparse": 15.534757808290443,
      "exact_match": true
    },
    {
      "n": 64,
      "density": 0.02,
      "nnz": 91,
      "dense_s": 0.0001155420031864196,
      "sparse_s": 4.209003236610442e-06,
      "speedup_dense_over_sparse": 27.451155699150014,
      "exact_match": true
    },
    {
      "n": 128,
      "density": 0.01,
      "nnz": 174,
      "dense_s": 0.00040066599467536435,
      "sparse_s": 5.166999471839517e-06,
      "speedup_dense_over_sparse": 77.54326216966346,
      "exact_match": true
    }
  ],
  "conclusion": "PASS_SCALE_REGIME",
  "finished_at": "2026-11-29T14:31:27.213883+08:00"
}
```


## 0.1 n=5 对账（E04 vs SCALE）

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- 裁决: **DIFFERENT_CONFIGS_NOT_REPRO_DRIFT**（不同配置，非同配置复现差）
- 禁止合并/平均；主证仍为 `EXP-CA-R3-E04-SPARSE`
- 证据: `EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_SPARSE_N5_RECONCILE_20261129/reconcile.json`
- 要点: E04 稠密是 NumPy `A@x`；SCALE 稠密是纯 Python → 同 n=5 结论可相反

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_FAIL**
- 收窄范围: 静态 SpMV 微基准（非动态稀疏重构）
- 未覆盖/未测: "NOT_MEASURED"

### R07 A/B/C/A2 标签

| 标签 | 实现要点 | 适用结论 |
| --- | --- | --- |
| A 主证 | NumPy dense + python/`np.zeros` sparse；静态 matvec；20000 loops | 加速 REJECTED（主证） |
| A2 单因素 | **稀疏同 A**；只把 dense 换成 python→ndarray | 相对纯 Python dense 可变快；证明后端敏感 |
| B SCALE | 双端纯 Python list；随机矩阵 | regime 探索，不覆盖主证 |
| 动态重构 | — | **NOT_MEASURED** |

单因素复跑摘要: `speedup(numpy_dense/sparse)=0.3111`；
`speedup(python_dense/sparse)=0.6399`。

## 0.3 因素网格纠正

- Cursor: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- A2（稀疏固定 np.zeros，只改稠密）**不能翻转**；A3/A4 改稀疏容器后才可能更快 → **多因素**
- 动态重构: NOT_MEASURED
- 证据: `reports/R07_FACTOR_GRID.json`

## Abstract

本文在 LONGHUN 本地资产上，对「动态稀疏计算」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：生克/图矩阵稠密运算浪费算力

待验证假设：在 LONGHUN 本地资产上，动态稀疏计算 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：CSR/CSC 稀疏格式；稀疏 MoE；动态稀疏训练

局限：动态模式变化导致重打包成本

参考文献：

- https://en.wikipedia.org/wiki/Sparse_matrix
- https://arxiv.org/abs/1701.06538

## 3. Method

### 3.1 数学表达

y=Ax；稀疏：仅对 (i,j)∈nnz(A) 累加；复杂度 O(nnz) vs O(n²)。

### 3.2 算法设计

5×5 生克风格矩阵稠密 vs 非零列表。

- 基线：dense matvec
- 优化：sparse matvec

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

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
  "hypothesis_result": "SPLIT — 正确性 EXACT_MATCH；加速 REJECTED（sparse/dense=3.277× 更慢，speedup=0.305）；动态重构成本未测；5×5 微基准不能外推 CSR 大图",
  "metrics": [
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
  "finished_at": "2026-11-29T14:02:04.089755+08:00"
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

决策：**CONDITIONAL_FAIL**（正确性通过；加速驳回）。后续：扩大真实任务负载、补 ENERGY 计量、将预测器接入调度器（R01/R03）做闭环。

## Appendix · Reproducibility

- Lab: `15_LABS/计算科学学院_001/`
- Evidence: `LOCAL:longhun-ide/EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_FINALE_20261129`
- Study JSON: `research/CA-R07.json`
- generated_at: 2026-11-29T14:04:29.081178+08:00
