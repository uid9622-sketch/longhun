<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# CA-R10 Baseline Errata (2026-11-29)

- DNA: `#龍芯⚡️2026-11-29-R10-BASELINE-ERRATA-UID9622`
- Manuscript: `manuscripts/v0.1/CA-R10_Computational_Resource_Prediction.md`

## Verdict

1. Model test MAPE (ratio) **1.3133** and historical naive MAPE **52.1347** are both **ratios** (not percent-points). Recomputation matches.
2. **`beats_naive` / “model beats baseline” is WITHDRAWN.** The historical constant was fit on the **test-set actual mean** (label leakage). Arithmetic True under that invalid baseline is **not** a valid superiority claim, and must **not** be rewritten as “proven worse.”
3. Compliant **train-only** constant baseline: **MISSING** (train actuals not archived). Do not substitute test labels; do not re-run experiments solely to invent a number.
4. `hist:EXP-CA-R3-E07-INDEX` was **not in training** but **remains in test evaluation** absent prior exclusion evidence.
5. **CONDITIONAL_PASS** means only the pre-declared engineering gate `test MAPE(ratio) < 1.5`. It does **not** mean beats-baseline, high precision, cross-device, hard real-time, or energy readiness.

Contact: longhun9622@icloud.com
