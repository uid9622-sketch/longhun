<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# 可信计算结果复用（Verifiable Computation Reuse）

- research_id: `CA-R06`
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
- hypothesis_result: CONDITIONAL_SUPPORT — E01 缓存加速可引用；E10 去重本机 speedup=0.960（略慢）不得宣称全面加速；复用键需扩环境维度；文献链接待逐条核实
- PRIMARY 实验: `EXP-CA-R3-E10-DEDUP`
- CITED 实验（非主证）: `EXP-CA-R2-E01-CACHE`

## 0.2 Remaining-Work 收口

- Cursor 协作编号: `9d0827b1-9af8-499d-8680-67ff7e260b76`
- DNA: `#龍芯⚡️2026-11-29-COMPUTATION-ACADEMY-REMAINING-WORK-UID9622`
- CONFIRM: `#CONFIRM🌌9622-ONLY-ONCE🧬LK9X-772Z`
- local_decision: **CONDITIONAL_PASS**
- 收窄范围: 缓存命中加速 + 哈希去重微基准（非证明计算正确）
- 未覆盖/未测: []

- 复用键缺: env/deps/version；已验证=命中路径结果哈希一致，非过程证明

## Abstract

本文在 LONGHUN 本地资产上，对「可信计算结果复用」开展可复现对照研究。方法遵循 DISCOVER→REUSE→APPEND→VERIFY：先检索先验文献与开源实现，再绑定学院效率实验与公式真源（F01/F01p/F02/F13/F29 等），最后给出带误差分账的结论。Energy/GPU 无法测量处置为 UNKNOWN，禁止补造。

## 1. Introduction

现实问题：已验证 runs 难以按哈希安全复用

待验证假设：在 LONGHUN 本地资产上，可信计算结果复用 可比基线降低可测量成本且不降低可复现正确性。

## 2. Related Work（先验）

现有方法：内容寻址复用（hash）；Merkle 证明；可验证计算缓存

局限：哈希碰撞/环境漂移导致复用失效；需绑定参数与引擎版本

参考文献：

- https://en.wikipedia.org/wiki/Merkle_tree
- https://en.wikipedia.org/wiki/Content-addressable_storage

## 3. Method

### 3.1 数学表达

结果复用键 k=H(algo,params,input)；若 store[k] 存在则返回，否则计算并写入。

### 3.2 算法设计

内容寻址去重 + 数字根缓存。

- 基线：无缓存全量计算
- 优化：dict/lru 缓存与 hash dedup

## 4. Experiments

统一环境：LOCAL_ONLY · Python 3.12 · 同进程对照。评价指标：Latency, CPU, Peak Memory(ru_maxrss), Operation Count, Accuracy/Error 分账, Reproducibility(result_hash)。

### EXP-CA-R2-E01-CACHE

- 算法: digital_root owner canon
- 基线时延: 0.000518916996952612
- 优化时延: 0.0003455830010352656
- 准确率分类: "EXACT_MATCH"
- result_hash: `f365271775607505f48559595ff5bb06112062be6d7e6029fe4d7ada0a232fd1`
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
  "hypothesis_result": "CONDITIONAL_SUPPORT — 精确复用成立；跨环境复用需绑定引擎/参数版本（未测）",
  "metrics": [
    {
      "experiment_id": "EXP-CA-R2-E01-CACHE",
      "baseline_time_s": 0.000518916996952612,
      "optimized_time_s": 0.0003455830010352656,
      "baseline_cpu_s": 0.0005179999999999976,
      "optimized_cpu_s": 0.000345000000000005,
      "accuracy": "EXACT_MATCH",
      "result_hash": "f365271775607505f48559595ff5bb06112062be6d7e6029fe4d7ada0a232fd1",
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
  "finished_at": "2026-11-29T14:02:04.089502+08:00"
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
- Study JSON: `research/CA-R06.json`
- generated_at: 2026-11-29T14:04:29.080827+08:00
