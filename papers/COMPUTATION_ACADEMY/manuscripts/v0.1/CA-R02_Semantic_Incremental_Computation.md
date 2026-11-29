<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 语义增量计算（Semantic Incremental Computation）

- research_id: `CA-R02`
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
- hypothesis_result: CONDITIONAL_SUPPORT_ON_CACHE_ONLY — 主题「语义增量」未兑现；E01 缓存加速可复现；E10 去重略慢归 R06 主证；禁止把缓存实验改称语义图
- PRIMARY 实验: `EXP-CA-R2-E01-CACHE`, `EXP-CA-R2-E02-INCREMENTAL-CACHE-NORMALIZE`
- CITED 实验（非主证）: `EXP-CA-R3-E10-DEDUP`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: 缓存/归一化复用（cache reuse），非完整语义增量
- 未覆盖/未测: ["语义依赖图", "变更传播", "增量—全量一致性证明"]

- 验收口径收窄为 **cache reuse**；语义依赖图 NOT_BUILT

## Abstract

本文在 LONGHUN 本地资产上，对「语义增量计算」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：语义资产变更后全量重算成本高，需增量复用

待验证假设：在 LONGHUN 本地资产上，语义增量计算 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：Self-adjusting computation (Acar)；Differential Dataflow / Naiad

局限：通用增量框架重；语义资产变更需自定义依赖图

参考文献：

- https://dl.acm.org/doi/10.1145/1480945.1480946
- https://www.cidrdb.org/cidr2013/Papers/CIDR13_Paper111.pdf

## 3. Method

### 3.1 数学表达

设计算 C(x)，输入变为 x'；增量算子 Δ 满足 C(x') = reuse(C(x), Δ(x,x'))，复用度 ρ=1-|recompute|/|C|。

### 3.2 算法设计

全量重算 vs 缓存命中归一化；哈希去重复用。

- 基线：normalize(use_cache=False) / 全量 hash
- 优化：normalize(use_cache=True) / dedup hash reuse

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R2-E02-INCREMENTAL-CACHE-NORMALIZE

- 算法: formula_core.normalize (+ F13 cross-check)
- 基线时延: 0.00695658300537616
- 优化时延: 0.0025098749974858947
- 准确率分类: "EXACT_MATCH"
- result_hash: `0c09b6ea5185d93482edf6ca2e1fee5cd6059fe7cf2af913582aaffd8613d7da`
- energy/gpu: UNKNOWN/UNKNOWN
### EXP-CA-R3-E10-DEDUP

- 算法: hash all vs dedup reuse
- 基线时延: 0.0005211669995333068
- 优化时延: 0.000542665999091696
- 准确率分类: "EXACT_MATCH"
- result_hash: `03a81d9dc3cbe48d0b5dbb482af1e0720f8c02846b7158259004b8773d51f1c2`
- energy/gpu: UNKNOWN/UNKNOWN



## 5. Results

```json
{
  "decision": "CONDITIONAL_PASS",
  "hypothesis_result": "CONDITIONAL_SUPPORT — 同输入重复场景精确一致且时延下降；语义级依赖图未建",
  "metrics": [
    {
      "experiment_id": "EXP-CA-R2-E02-INCREMENTAL-CACHE-NORMALIZE",
      "baseline_time_s": 0.00695658300537616,
      "optimized_time_s": 0.0025098749974858947,
      "baseline_cpu_s": 0.006815000000000002,
      "optimized_cpu_s": 0.0025099999999999983,
      "accuracy": "EXACT_MATCH",
      "result_hash": "0c09b6ea5185d93482edf6ca2e1fee5cd6059fe7cf2af913582aaffd8613d7da",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    },
    {
      "experiment_id": "EXP-CA-R3-E10-DEDUP",
      "baseline_time_s": 0.0005211669995333068,
      "optimized_time_s": 0.000542665999091696,
      "baseline_cpu_s": 0.0005209999999999937,
      "optimized_cpu_s": 0.0005420000000000008,
      "accuracy": "EXACT_MATCH",
      "result_hash": "03a81d9dc3cbe48d0b5dbb482af1e0720f8c02846b7158259004b8773d51f1c2",
      "energy": "UNKNOWN",
      "gpu": "UNKNOWN"
    }
  ],
  "missing_experiments": [],
  "originality_claim": "FORBIDDEN",
  "note": "研究小结基于本地已执行对照实验；非论文级完备研究",
  "finished_at": "2026-11-29T14:02:04.088306+08:00"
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
- Study JSON: `research/CA-R02.json`
- generated_at: 2026-11-29T14:04:29.079232+08:00
