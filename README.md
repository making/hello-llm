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
llm-token.exchange.roles[github-making].route: example.llm.example.com
```

The workflow runs on manual dispatch. It requests the default GitHub OIDC audience, which is the
repository owner URL (`https://github.com/making`). If the console uses a dedicated audience, change
`core.getIDToken()` in `.github/workflows/llm.yml` to `core.getIDToken('llm-token-console')` and
update `bound-audiences` accordingly.

## Run

Trigger it manually:

- Actions tab: select `hello-llm` and click "Run workflow". The optional `message` input is sent to
  the LLM.
- CLI: `gh workflow run llm.yml -f message="Hello from gh"`

## Claude Code

`.github/workflows/claude.yml` calls the reusable
[`claude-code-with-local-llm.yaml`](https://github.com/categolj/workflows/blob/main/.github/workflows/claude-code-with-local-llm.yaml)
workflow. Trigger it manually with a prompt:

- Actions tab: select `claude` and click "Run workflow".
- CLI: `gh workflow run claude.yml -f prompt="Explain this repository"`

The reusable workflow installs Claude Code with the native installer, sets the Anthropic-compatible
environment variables from the console's Claude Code sample, and runs `claude -p "$PROMPT"` with
`acceptEdits` and the `Read`, `Write`, `Edit`, `git` and `gh` tools allowed. It has
`contents: write` and `pull-requests: write`, so Claude Code can create a branch, push it and open a
pull request.

A pull request created with `GITHUB_TOKEN` does not trigger other workflows. Use a personal access
token or a GitHub App token if the pull request must run CI.
