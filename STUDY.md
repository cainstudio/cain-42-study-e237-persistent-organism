# e237-persistent-organism-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000170 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T00:37:58Z |
| Merkle root | `c0fb5fe1eb63ee3f7b660064ef6b6ee54833af9a138a462ca9eb6520eee9196c` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PERSISTENT_GOVERNED_ORGANISM_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e237-persistent-organism-2026-11-25/`.

## Contents

- `E237_ACCEPTANCE_REGISTRY.json`
- `E237_COMPLETION.json`
- `E237_EPISODES.json`
- `E237_FINAL_REPORT.md`
- `E237_GOVERNANCE.json`
- `E237_LIMITATIONS.md`
- `E237_MANIFEST.json`
- `E237_NEXT_RESEARCH_PLAN.md`
- `E237_OMEGA_SEAL.json`
- `E237_PREREGISTRATION.json`
- `E237_PREREGISTRATION_FREEZE.json`
- `E237_PUBLIC_SUMMARY.md`
- `E237_RUN_REPORT.json`
- `E237_SALTS_REVEALED.json`
- `E237_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e237_offline.py`
