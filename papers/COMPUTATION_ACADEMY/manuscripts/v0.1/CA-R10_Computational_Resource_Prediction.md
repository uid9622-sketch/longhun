<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 计算资源预测（Computational Resource Prediction）

- research_id: `CA-R10`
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
- hypothesis_result: CONDITIONAL_SUPPORT — test MAPE=1.3133（比例）<1.5 工程门槛；主评估=`predictions_test`（含 hist 行）；E05/E11/E07 **实验文件**不作 R10 PRIMARY；**hist:E07 未进训练，但仍计入测试评估**
- MAPE: **1.313313（比例）** = 131.33% 相对误差；不是把 1.3133 当成 1.3133%
- PRIMARY 实验: `CA_R10_resource_predictor.json`
- 非 PRIMARY 实验文件: `EXP-CA-R3-E05-BATCH`, `EXP-CA-R3-E11-SCHED`, `EXP-CA-R3-E07-INDEX`（**注意**: `hist:EXP-CA-R3-E07-INDEX` 仍在下方评估表）
- hist:E07 状态: **未进训练，但仍计入测试评估**

### predictions_test（主评估表）

| kind | n | actual_s | pred_s | abs_rel_err |
| --- | --- | --- | --- | --- |
| digital_root | 50 | 2.208e-06 | 5.07721e-06 | 1.2995 |
| digital_root | 800 | 2.7792e-05 | 2.39117e-05 | 0.1396 |
| normalize | 100 | 3.58299e-06 | 1.54575e-05 | 3.3141 |
| normalize | 1600 | 3.5875e-05 | 7.27988e-05 | 1.0292 |
| matvec_dense | 1 | 1.667e-06 | 2.4356e-06 | 0.4611 |
| matvec_dense | 2 | 3.5e-06 | 9.9397e-06 | 1.8399 |
| matvec_sparse | 2 | 4.875e-06 | 2.67669e-06 | 0.4509 |
| hash_dedup | 50 | 1.7875e-05 | 9.26189e-05 | 4.1815 |
| hash_dedup | 800 | 0.000275792 | 0.000436198 | 0.5816 |
| hist:EXP-CA-R3-E07-INDEX | 6200 | 0.00239288 | 0.00136999 | 0.4275 |
| hist:EXP-CA-R2-E01-CACHE | 20000 | 0.000518917 | 0.000144518 | 0.7215 |

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: 同机合成负载 ridge-log 时延粗估计
- 未覆盖/未测: []

### R10 门槛与基线

- MAPE 定义: 比例 mean(|pred-actual|/actual)；**1.3133 ≈ 131.33%**
- 预定义工程门槛: `< 1.5` → 故仍记 CONDITIONAL_PASS
- 朴素常数基线 MAPE（历史·测试均值拟合）: **52.1347**；**beats_naive=WITHDRAWN**（泄漏比较无效；≠已证更差）
- 合规 train-only 常数基线: **MISSING**
- CONDITIONAL_PASS 仅绑定门槛 `<1.5`，不表示优于基线
- 可用于: 同机合成负载相对排序的粗估计, 在预定义门槛下的条件通过记录
- 不可用于: 硬实时截止保证, 跨机/跨硬件预算, ENERGY/GPU 决策（UNKNOWN）, 单次微秒级绝对时延承诺

## 0.3 Baseline Errata（2026-11-29 · 基线对账勘误）

- DNA: `#龍芯⚡️2026-11-29-R10-BASELINE-ERRATA-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- Cursor 协作: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- 证据: `EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_REMAINING_WORK_20261129/R10_MAPE基线对账_20261129.md` · `R10_基线勘误_20261129.json`
- **MAPE 单位**: 模型 1.313313… 与历史常数基线 52.134687… **均为比例**，同一 11 条 `predictions_test` 复算一致。
- **beats_naive /「模型优于基线」**: **WITHDRAWN**。历史常数由**测试集 actual 均值**拟合（标签泄漏）；算术 True 不作有效优势结论；**不得**改写成「已证明更差」。
- **合规 train-only 常数基线**: **MISSING**（训练 actual 未存档；禁止用测试标签顶替；禁止为补数重测）。
- **hist:EXP-CA-R3-E07-INDEX**: **未进训练，但仍计入测试评估**；无事先排除证据则保留该测试行。
- **CONDITIONAL_PASS 含义收窄**: 仅表示预设工程门槛 `test MAPE(ratio)<1.5`；**不是**优于基线、高精度、跨设备、硬实时或能耗预测就绪。

## Abstract

本文在 LONGHUN 本地资产上，对「计算资源预测」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：缺少对时延/内存/能耗的事前估计

待验证假设：在 LONGHUN 本地资产上，计算资源预测 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：Roofline 模型；性能计数器；ML 资源预测

局限：跨硬件泛化差；ENERGY 常 UNKNOWN

参考文献：

- https://en.wikipedia.org/wiki/Roofline_model
- https://doi.org/10.1145/1498765.1498785

## 3. Method

### 3.1 数学表达

log λ̂ = w·φ(n,ops,kind)；φ=[1,log2 n,log2 ops,kind_id,ops/n]；ridge(λ=1e-2)。

### 3.2 算法设计

合成五类工作负载扫描 + 吸收学院历史实验时延点；闭式 ridge 拟合；测试集 stride 划分。

- 基线：无预测直接执行 / 朴素常数预测
- 优化：CA-R10-RIDGE-LOGLATENCY-v1

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### CA_R10_resource_predictor.json

见模型文件与 metrics。



## 模型规格

- model_id: `CA-R10-RIDGE-LOGLATENCY-v1`
- features: ['bias', 'log_n', 'log_ops', 'kind_id', 'ops_per_n']
- weights: `[-14.393522575386093, -0.6152028456590257, 1.0026037983892429, 0.7259325582286807, 0.016339423551045954]`
- test_mape_latency: **1.3133**
- decision: **CONDITIONAL_PASS**


## 5. Results

```json
{
  "decision": "CONDITIONAL_PASS",
  "metrics": {
    "train_n": 30,
    "test_n": 11,
    "train_mape_latency": 1.130079156932524,
    "test_mape_latency": 1.3133130857076265,
    "train_rmse_log": 1.4599893656240386,
    "test_rmse_log": 0.9442769842644303,
    "hist_points_absorbed": 6
  },
  "hypothesis_result": "CONDITIONAL_SUPPORT — MAPE(ratio)<1.5 only; beats_naive WITHDRAWN; 跨机/ENERGY仍 UNKNOWN",
  "model_path": "15_LABS/计算科学学院_001/models/CA_R10_resource_predictor.json",
  "originality_claim": "FORBIDDEN — ridge/log 回归为经典方法",
  "finished_at": "2026-11-29T14:04:29.054184+08:00"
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

决策：**CONDITIONAL_PASS**（仅 MAPE<1.5 工程门槛；基线优势结论已撤回）。后续：扩大真实任务负载、补 ENERGY 计量、将预测器接入调度器（R01/R03）做闭环；补存 train actual 后方可重做合规基线比较。

## Appendix · Reproducibility

- Lab: `15_LABS/计算科学学院_001/`
- Evidence: `/Users/zuimeidedeyihan/longhun-ide/EVIDENCE/MICRO_LOOP_COMPUTATION_ACADEMY_FINALE_20261129`
- Study JSON: `research/CA-R10.json`
- generated_at: 2026-11-29T14:04:29.082378+08:00
