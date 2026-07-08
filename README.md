# Secret Scanner

Scan pull requests for hardcoded secrets before they reach production.

## What it does
Greps PR-diffed files for common secret patterns (AWS keys, GitHub tokens, OpenAI keys, private-key blocks, and a generic password/token pattern) and fails the workflow when a match is found.

## Usage
```yaml
- uses: CodeGero/secret-scanner@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    fail-on-secret: 'true'   # set 'false' to report only
```

## Inputs
| Input | Required | Default | Description |
|---|---|---|---|
| `github-token` | yes | — | Token used to post PR comments. |
| `fail-on-secret` | no | `true` | Fail the workflow when a secret is detected. |

## Supported patterns
AWS access keys, GitHub tokens, OpenAI keys, PEM private-key blocks, and a generic `(?i)(password|secret|token|api[_-]?key)` matcher.

> Note: the generic matcher uses PCRE syntax; on non-GNU `grep` runners it is automatically downgraded to a case-insensitive ERE match.

## License
MIT — free to use. Premium support via [Gumroad](https://kryptorious.gumroad.com/l/jbvet).
