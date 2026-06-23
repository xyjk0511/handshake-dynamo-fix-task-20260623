# log-report fixed task

This repository contains the corrected Harbor task for the "Fix the Broken Terminal-Bench Task" assessment.

## Validation

Run from the repository root:

```bash
uv tool run --from harbor harbor run -p . --agent oracle -o jobs-oracle -y
uv tool run --from harbor harbor run -p . --agent nop -o jobs-nop -y
```

Expected outcome:

- `oracle` scores `1`
- `nop` scores `0`

Saved verifier evidence is included under `evidence/`.
