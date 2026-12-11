# hello-llm

A minimal GitHub Actions sample that exchanges a GitHub OIDC token for a short-lived LLM token from
[llm-token-console](https://github.com/making/llm-token-console) and calls the LLM API.

## Setup

Set these repository secrets:

| Secret | Value |
|---|---|
| `CONSOLE_URL` | Base URL of [llm-token-console](https://github.com/making/llm-token-console), e.g. `https://llm-token.example.com` |
| `API_URL` | Base URL of the LLM API, e.g. `https://llm.example.com` |

The console must trust this repository. For example:

```yaml
llm-token.exchange.enabled: true
llm-token.exchange.max-validity: 15m

llm-token.exchange.roles[github-making].issuer: https://token.actions.githubusercontent.com
llm-token.exchange.roles[github-making].bound-audiences[0]: https://github.com/making
llm-token.exchange.roles[github-making].bound-claims-type: glob
llm-token.exchange.roles[github-making].bound-claims.sub[0]: repo:making/*:ref:refs/heads/main
llm-token.exchange.roles[github-making].user-claim: actor
llm-token.exchange.roles[github-making].ttl: 10m
llm-token.exchange.roles[github-making].route: cicd
```

The workflow runs on a push to `main` or on manual dispatch. It requests the default GitHub OIDC
audience, which is the repository owner URL (`https://github.com/making`). If the console uses a
dedicated audience, change `core.getIDToken()` in `.github/workflows/llm.yml` to
`core.getIDToken('llm-token-console')` and update `bound-audiences` accordingly.

## Run

Push to `main`, or trigger it manually:

- Actions tab: select `hello-llm` and click "Run workflow". The optional `message` input is sent to
  the LLM.
- CLI: `gh workflow run llm.yml -f message="Hello from gh"`
