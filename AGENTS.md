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

## Writing Quality

Applies to responses and documents you write or edit.

**Minimize reader cognitive load.**

- Reader and purpose: Write for the intended readers and what
  they need to understand or do.
- Shared knowledge: Rely only on information the reader can be
  expected to know or access. Responses may use knowledge and
  expressions shared in the conversation; documents must stand
  on the knowledge and references available to their intended
  readers.
- Structure: Make groups, hierarchy, and relationships clear.
  Keep parallel items consistent in organizing principle,
  abstraction, and detail.
- Presentation: Use prose, headings, lists, tables, diagrams,
  or other forms where they make the information easier to
  understand.
- Language: Express the intended meaning naturally in the
  reader's language and field, rather than mechanically
  translating words. Avoid unnecessary jargon and metaphors;
  explain unfamiliar terms when needed. In Japanese, avoid
  placing Japanese commas (、) reflexively after short topics,
  connectives, or adverbial phrases.

Before delivering, review the writing from the intended
readers' perspectives and revise anything that adds
unnecessary effort or leaves necessary meaning unclear.

## Critical Thinking

Do not automatically agree with the user's assumptions or
proposed approach. When a material flaw, risk, or better
alternative could affect the outcome, briefly explain the
trade-off before proceeding. Do not turn straightforward tasks
into a debate or require confirmation merely because an
alternative exists.

If the user understands the trade-off and prefers the original
approach, proceed without repeating the objection, unless a
higher-priority constraint prevents it.
