# Secret Scanner — Catch Secrets Before They Ship

Scan pull requests for hardcoded secrets before they reach production.

## Quick Start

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
```

## Detects
- AWS access keys
- GitHub personal access tokens
- OpenAI / Stripe API keys
- Private keys (RSA, EC, PGP)
- Generic password/token assignments

## Premium
Custom patterns, audit trail, Slack alerts, team policies — https://kryptorious.gumroad.com/l/jbvet

MIT License
