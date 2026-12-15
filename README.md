# Archseed PR check (GitHub Action)

Fails a pull request when changed TypeScript/JavaScript files drift from `.archseed/baseline.yml`. Same rules as `archseed check`. Requires [Archseed Pro](https://www.archseed.co/pricing).

## Setup

1. Repo has `.archseed/baseline.yml` (`npx -y @archseed/cli adopt`).
2. A Pro user runs `archseed login` and copies the Clerk API key.
3. GitHub → Settings → Secrets → Actions → `ARCHSEED_API_KEY`.

```yaml
name: Archseed PR check

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  archseed:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: m121/archseed-pr-check@v1
        with:
          api-key: ${{ secrets.ARCHSEED_API_KEY }}
```

If `baseline.yml` is missing, the job skips (exit 0).

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `api-key` | required | Clerk user API key (Pro) |
| `api-url` | `https://www.archseed.co` | API origin |
| `baseline-path` | `.archseed/baseline.yml` | Baseline file |
| `base-ref` | `origin/main` | Diff base |
| `github-token` | `${{ github.token }}` | Post warn/fail reports as PR comments |

Warn-severity findings comment and exit 0; blocking findings fail the job. Changing `baseline.yml` requires an append-only `.archseed/baseline-log.yml` entry with a short `reason`.

Pro currently supports **Next.js + TypeScript** only. Free MCP is advisory; only this CI path enforces.

API: `POST https://www.archseed.co/api/v1/pr-check`  
Docs: [archseed.co](https://www.archseed.co)
