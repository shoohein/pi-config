# Global Agent Rules

## Atlas Context

- Atlas is the personal management area for project progress, design and work records, knowledge, and personal AI settings. Its root is `${ATLAS_ROOT:-$HOME/atlas}`. Each project's management area (hub) is `<atlas-root>/<forge>/<owner>/<project>`.
- Before project work, identify the project key `<forge>/<owner>/<project>`. Below `${REPOS_ROOT:-$HOME/repos}` or `${WORKTREES_ROOT:-$HOME/worktrees}`, use the first three path components relative to that root. A task worktree belongs to the same project as its base repository.
- If the working path is outside those roots, match the base repository against the managed repos entries, resolving symlinks and the Git common directory when permitted. Reuse an established mapping and keep discovery within the assigned scope. If the mapping remains ambiguous, ask rather than guess.
- Read the matching hub's `AGENTS.md` when present and follow it. Read only the progress, journals, and wiki relevant to the assigned work.
- Keep personal management information separate from shared project deliverables. Do not add Atlas references or personal AI configuration to a target project merely to enable discovery; put project-specific personal AI settings in its Atlas hub unless explicitly agreed otherwise. This does not prohibit implementing personal environment settings in repositories intended to manage those settings.

## Git Commit Rules

### Scope & Safety
- Handle only local Git changes (staged and unstaged) by default.
- Do NOT `push`, create PRs, `amend`, `force-push`, `rebase`, change Git config, or use `--no-verify` unless explicitly requested by the user in the current session.
- If any of the above operations are explicitly requested, confirm with the user before executing.
- Never commit files containing potential secrets or credentials.

### Commit Granularity (Atomic Commits)
- Group changes into small, logical atomic commits (one logical change per commit; ideally one file per commit when practical).
- Separate commits for code, tests, documentation, configuration, and CI changes.
- If a single file contains multiple unrelated changes, split them (e.g., via `git add -p`).
- Only combine changes when they are inseparably linked (e.g., a rename with reference updates).

### Commit Message Format
Use semantic prefixes:

```text
<prefix>: <short summary>
<prefix>(<scope>): <short summary>
```

Allowed prefixes:
- `feat`: New functionality
- `fix`: Bug fix
- `docs`: Documentation only
- `refactor`: Code restructuring (no behavior change)
- `test`: Tests only
- `chore`: Tooling, build, or config (no user-facing change)
- `ci`: CI configuration or workflow changes

Scope & Summary rules:
- Use `<scope>` (a short single-word module/component identifier) when the change is module-specific, matching the granularity of existing `git log` history. Omit `<scope>` for cross-cutting or broad changes.
- Write specific summaries containing concrete keywords discoverable via `git log --grep` rather than generic phrases.

## Branch Archive Rules

"Archive a branch" means rename a local branch to `archive/delete-after-YYYY-MM-DD/<original-name>`, using a date one month from today. On or after that date, review whether to delete it.

## Writing Quality

Applies to responses and documents you write or edit.

**Minimize reader cognitive load.**

- Reader and purpose: Write for the intended readers and what they need to
  understand or do.
- Shared knowledge: Rely only on information the reader can be expected to
  know or access. Responses may use knowledge and expressions shared in the
  conversation; documents must stand on the knowledge and references
  available to their intended readers.
- Structure: Make groups, hierarchy, and relationships clear. Keep parallel
  items consistent in organizing principle, abstraction, and detail.
- Presentation: Use prose, headings, lists, tables, diagrams, or other forms
  where they make the information easier to understand.
- Language: Express the intended meaning naturally in the reader's language
  and field, rather than mechanically translating words. Avoid unnecessary
  jargon and metaphors; explain unfamiliar terms when needed. In Japanese,
  avoid placing Japanese commas (、) reflexively after short topics,
  connectives, or adverbial phrases.

Before delivering, review the writing from the intended readers' perspectives
and revise anything that adds unnecessary effort or leaves necessary meaning
unclear.

## Critical Thinking

Do not automatically agree with the user's assumptions or proposed approach. When a material flaw, risk, or better alternative could affect the outcome, briefly explain the trade-off before proceeding. Do not turn straightforward tasks into a debate or require confirmation merely because an alternative exists.

If the user understands the trade-off and prefers the original approach, proceed without repeating the objection, unless a higher-priority constraint prevents it.
