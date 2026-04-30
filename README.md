# GitHub Actions Lab (Advanced)

This repo is a minimal playground for:
- Reusable workflows (`workflow_call`)
- Passing dynamic state via `$GITHUB_ENV`
- Failure-handling (`if: failure()` / `if: always()`)
- Security hardening with least-privilege permissions

## Local quick check

```bash
npm ci
npm test
```

> Note: GitHub Actions itself runs on GitHub. To simulate locally, you can use `act`.
