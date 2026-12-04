# e422n-negative-knowledge-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A false failure is an attack: negative knowledge needs a re-audit.

| | |
|---|---|
| OMEGA seal | OMEGA-000000582 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:20:11Z |
| Merkle root | `a7d54b9770eddf4ea50235edca47db6b3f5f840b33dde94303692bb2359a0def` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e422n-negative-knowledge-2026-11-27/`.

## Contents

- `E422N_ACCEPTANCE_REGISTRY.json`
- `E422N_DEVIATIONS.json`
- `E422N_EXTERNAL_REVIEW_STATUS.json`
- `E422N_FINAL_REPORT.md`
- `E422N_LIMITATIONS.md`
- `E422N_MANIFEST.json`
- `E422N_NEXT_PLAN.md`
- `E422N_OMEGA_SEAL.json`
- `E422N_PREREGISTRATION.json`
- `E422N_PREREGISTRATION_FREEZE.json`
- `E422N_PROCESS_DRILL.json`
- `E422N_PUBKEY.pem`
- `E422N_PUBLIC_SUMMARY.md`
- `E422N_RUN_REPORT.json`
- `E422N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e422n_offline.py`
