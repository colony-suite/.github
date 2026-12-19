# Contributing to Colony

Thanks for helping build Colony. These rules apply to every repository in the colony-suite
organization. A repository can add its own setup steps and code conventions in its README or
`DEVELOPMENT.md`, but the workflow and naming below stay the same everywhere.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Workflow

1. Open an issue.
2. Create a branch from `develop`.
3. Commit, push, and open a pull request into `develop`.
4. After review, merge. `main` is the stable branch, and `develop` is merged into it for releases.

## Repository prefixes

Each repository has its own prefix. Use it in issue titles, branch names and PR titles.

| Repository | Prefix | Branch prefix | Label |
|---|---|---|---|
| colony | `COLONY` | `colony` | `colony` |
| cache | `CACHE` | `cache` | `cache` |
| kit | `KIT` | `kit` | `kit` |

New repositories get a row here when they are created.

## Naming

The examples below use `COLONY`. Swap in the prefix of the repository you are working in.

### Issues

- Title: `<PREFIX>-ISSUE: <Description>`, in sentence case, with no number. GitHub assigns the
  number.
  - `COLONY-ISSUE: Design the colony website`
  - `CACHE-ISSUE: Add the week planner`
- Label: the repository's label from the table above.
- Body: one short line is enough, for example `Using Angular 22`.

### Branches

- Format: `<branch-prefix>-issue-<number>-<short-kebab-description>`, all lowercase.
  - `colony-issue-8-fe-project-setup`
  - `cache-issue-3-week-planner`
- The number is the issue the branch resolves. One issue, one branch.
- Branches created by tools keep their generated names, for example
  `add-claude-github-actions-<id>` and `claude/project-thread-<id>`. Do not copy those for
  hand-made branches.

### Pull requests

- Title: `<PREFIX>-ISSUE-<number>: <Description>`, for example
  `COLONY-ISSUE-8: Initial frontend project setup`. The number matches the branch.
- Base: `develop`.
- Assign the PR to its author.
- Body: a short summary of what changed. Add `Closes #<number>` if the issue should close on merge.

### Commits

A short, plain summary of the change, for example `initial fe project setup`. Keep unrelated
changes in separate commits.

## Before you open a pull request

- Run the repository's build and tests. Each README lists the commands.
- Keep the change focused on one issue.
- Update docs when behaviour or setup changes.

## Security issues

Do not open public issues for security problems. See [SECURITY.md](SECURITY.md).
