# Changelog

## 1.0.0 (2026-03-04)

Initial release.

- **audit** command: analyze `settings.local.json` for redundant rules, duplicates, anti-patterns, malformed entries, missing rules, deny gaps, and cross-worktree drift
- **sync** command: copy canonical settings to all git worktrees with diff preview and confirmation
- Zero-config mode with automatic `CLAUDE.md` tool discovery
- Project-specific configuration via `.permissions-auditor.yml`
- Example configs for Python/dbt, Node.js, and Go projects
