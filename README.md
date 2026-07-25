# git-workflow

Agent skill encoding our company git practices.

## What it covers

- `master` is the main branch (`main` in a few repos — the skill detects it)
- Task branches only: `feature/`, `bugfix/`, `ops/` + Jira key, e.g. `feature/ABC-123`
- Commit messages start with the task number: `ABC-6789: fix something`
- Commit per logical group of changes; a green build is not a precondition
- English messages, under 100 characters, describing why
- Integrate with the main branch by rebasing the task branch — never merge into it

The full rules live in [SKILL.md](SKILL.md).

## Install

```bash
npx skills add <repo-url>
```

Or copy `SKILL.md` into your agent's skills directory, in a folder named `git-workflow`.
