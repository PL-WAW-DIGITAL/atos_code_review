---
applyTo: ".github/workflows/**,.github/actions/**"
---
# GitHub Actions security review

- Top-level `permissions:` must be present and minimal (default `contents: read`); flag `write-all` or unneeded `id-token`, `packages`, `pull-requests: write`.
- Flag `pull_request_target` or `workflow_run` that checks out or runs code from the PR head with secrets or write tokens.
- Flag untrusted input (`github.event.pull_request.title/body/head.ref`, issue/comment text, branch names) interpolated into `run:` scripts; require passing via `env:` and quoting.
- Third-party actions must be pinned to a full commit SHA, not a tag or branch.
- Secrets must not be echoed, written to artifacts/logs, or passed to untrusted steps; prefer OIDC over long-lived cloud keys.
- Flag `curl | bash`, self-hosted runners on public PRs, and `actions/checkout` with `persist-credentials` left on when not needed.
- Add `timeout-minutes` and `concurrency` for sensitive deploy jobs; deploys should use protected environments.
