# stunmesh-cla

Single source of truth for the stunmesh Individual Contributor License Agreement.

- [`CLA.md`](CLA.md) — the agreement text (v1.0)
- [`signatures/v1.0/cla.json`](signatures/v1.0/cla.json) — recorded signatures, shared across all stunmesh repositories; signing once covers every repository that uses this CLA
- [`action.yml`](action.yml) — composite action that runs the CLA check and records signatures here

## Using the CLA check in a stunmesh repository

1. Add a repository secret `STUNMESH_CLA_CHECK_TOKEN` containing a token with write access to this repository (classic PAT with `repo` scope, or a fine-grained PAT with contents read/write on `stunmesh-cla`).
2. Add `.github/workflows/cla.yml`:

```yaml
name: CLA

on:
  issue_comment:
    types: [created]
  pull_request_target:
    types: [opened, closed, synchronize]

permissions:
  actions: write
  pull-requests: write
  statuses: write

jobs:
  cla-check:
    runs-on: ubuntu-latest
    steps:
      - name: CLA check
        uses: tjjh89017/stunmesh-cla@main
        with:
          personal-access-token: ${{ secrets.STUNMESH_CLA_CHECK_TOKEN }}
```
