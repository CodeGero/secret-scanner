# Secret Scanner — Catch Secrets Before They Ship

[![Marketplace](https://img.shields.io/badge/Marketplace-secret--scanner-red)](https://github.com/marketplace/actions/secret-scanner)
[![Version](https://img.shields.io/badge/version-1.0.0-green)](https://github.com/CodeGero/secret-scanner/releases)

**Scan every PR for hardcoded secrets.** AWS keys, GitHub tokens, API keys, private keys — caught before they reach your repo.

---

## Quick Start

```yaml
- uses: CodeGero/secret-scanner@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What It Detects

- `AKIA...` — AWS access keys
- `ghp_...`, `gho_...` — GitHub tokens
- `sk-...` — OpenAI / Stripe API keys
- `-----BEGIN PRIVATE KEY-----` — RSA, EC, PGP keys
- `password=`, `secret=`, `token=` — Generic credentials

## Full CI Config

```yaml
name: Security
on: [pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: CodeGero/secret-scanner@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          fail-on-secret: 'true'
```

## Inputs

| Input | Default | What it does |
|-------|---------|-------------|
| `github-token` | *required* | For PR comments |
| `fail-on-secret` | `true` | Fail build on detection |

## What To Do If Secrets Are Found

1. **Revoke immediately** — Rotate the exposed credential
2. **Remove from code** — Use environment variables instead
3. **Add to .gitignore** — If it's a local config file
4. **Use `git filter-branch`** — If the secret is in git history

## Premium

https://kryptorious.gumroad.com/l/jbvet — Custom patterns, audit trails, Slack alerts, team policies.

MIT License
