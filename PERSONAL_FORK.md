# Personal CLIProxyAPI fork

Owner: josh-cooper. This is a personal tool, not a ReadyTech organization project.

## Selected baseline

- Upstream: router-for-me/CLIProxyAPI
- Source: v8.0.40, commit d946c4fba6fc9a5cfbca1f3d85184d62ad2fb683
- Default branch: personal-stable
- The baseline is not a claim of a full security audit.
- GitHub Actions are disabled. Upstream changes are never merged or synced automatically.

## Update policy

Update deliberately when a new model is needed, a provider changes authentication/protocol/usage-limit headers, functionality breaks, or a security fix is needed. Adopting an entire upstream release after review is acceptable; cherry-picking is optional.

Select immutable source commits and dependencies. Inspect the release diff and any new network/update/plugin behavior before building. Do not run unreviewed upstream workflows or release scripts. Build with a selected Go toolchain and read-only dependencies; avoid fetching moving catalogs during builds. Record source and artifact hashes, retain a rollback build, and run functional and relevant regression checks before switching the live service.

The deployed configuration must keep all model catalogs local and all management-panel downloads disabled. The Codex client catalog contains base instructions and must be treated as trusted input. Do not introduce automatic binary, catalog, dashboard or plugin updates. Provider OAuth refresh and quota polling remain normal runtime operations.

Never commit OAuth credentials, client keys, management keys, request logs or personal coding transcripts to this repository.
