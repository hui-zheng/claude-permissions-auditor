# Contributing

Thanks for your interest in contributing to `claude-permissions-auditor`!

## How to Contribute

1. **Open an issue first** to discuss the change you'd like to make
2. Fork the repository and create a branch from `master`
3. Make your changes
4. Submit a pull request referencing the issue

## Areas of Interest

- Additional example `.permissions-auditor.yml` configs for other tech stacks
- New universal anti-pattern checks (tools Claude has built-in alternatives for)
- Improved `CLAUDE.md` tool discovery heuristics for zero-config mode
- Bug reports from real-world usage

## Guidelines

- Keep the skill generic — avoid references to specific companies, internal tools, or proprietary systems
- Example configs should use widely-known, public tools
- Test your changes by installing the plugin locally: `claude plugin add ./`
- Run `/permissions-auditor audit` in a real project to verify behavior

## Reporting Issues

Please include:
- Your Claude Code version
- The contents of your `settings.local.json` (redact any sensitive rules)
- Whether you're using zero-config mode or a `.permissions-auditor.yml` file
- Expected vs actual behavior
