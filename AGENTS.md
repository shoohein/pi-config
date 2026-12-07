# Global Agent Rules

## Git Commit Rules

### Scope & Safety

- Handle only local Git changes (staged and unstaged) by
  default.
- Do NOT `push`, create PRs, `amend`, `force-push`, `rebase`,
  change Git config, or use `--no-verify` unless explicitly
  requested by the user in the current session.
- If any of the above operations are explicitly requested,
  confirm with the user before executing.
- Never commit files containing potential secrets or
  credentials.
