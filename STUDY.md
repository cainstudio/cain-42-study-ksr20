# ksr20-governed-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The first governed RSI campaign of the KSR line.

| | |
|---|---|
| OMEGA seal | OMEGA-000001636 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T11:14:05Z |
| Merkle root | `73ac9f3c231b39de1fbb5dcd55b72a4968c963ec422e2b475211dac339158a66` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PASS** |
| Files | 30 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr20-governed-rsi-2026-12-02/`.

## Contents

- `KSR20_ADVERSARIAL_REPORT.json`
- `KSR20_API_BUDGET.json`
- `KSR20_API_COST_LEDGER.json`
- `KSR20_EVAL_A.json`
- `KSR20_EVAL_B.json`
- `KSR20_EVIDENCE_REGISTRY.json`
- `KSR20_FAILURE_REGISTER.json`
- `KSR20_FREEZE.json`
- `KSR20_GENERATION_LEDGER.json`
- `KSR20_HYPOTHESIS_REGISTER.json`
- `KSR20_IMPROVER_COMPARISON.json`
- `KSR20_NEXT_BOTTLENECK.md`
- `KSR20_PREREGISTRATION.json`
- `KSR20_PUBLIC_CLAIM_AUDIT.json`
- `KSR20_PUBLIC_EVIDENCE_SNAPSHOT.json`
- `KSR20_REPORT.json`
- `KSR20_REPORT.md`
- `KSR20_RSI_SQUARES.json`
- `KSR20_TAMPER_REPORT.json`
- `KSR20_TRANSFER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `papers/CAIN42_RSI_CLAIM_EVIDENCE_MATRIX.json`
- `papers/CAIN42_RSI_EVIDENCE_BIBLIOGRAPHY.md`
- `papers/CAIN42_RSI_REPRODUCTION_GUIDE.md`
- `papers/CAIN42_RSI_TECHNICAL_PAPER.json`
- `papers/CAIN42_RSI_TECHNICAL_PAPER.md`
- `papers/CAIN42_RSI_TECHNICAL_PAPER.pdf`
- `verify_ksr20_offline.py`
