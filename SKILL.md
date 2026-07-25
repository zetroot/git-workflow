---
name: git-workflow
description: Company git workflow — task branches (feature/, bugfix/, ops/ + Jira key), commit messages prefixed with the task number, frequent logical commits, and rebase-only integration with master. Use when creating a branch, staging, committing, syncing with master, resolving conflicts, undoing a change, or preparing a change for review, when working on a task with several changes inside it.
---

# Git Workflow

## Overview

Git is the safety net. Commits are save points, branches are sandboxes, history is documentation.
This skill encodes the practices used in this company. Where a general git guide and this
document disagree, **this document wins**.

Five rules cover almost everything:

1. The main branch is `master` (check — a few repos use `main`).
2. Never commit to the main branch. Work only in a task branch.
3. Every commit message starts with the task number.
4. Commit as soon as a logical group of changes is finished. Green build not required.
5. Integrate the main branch into your work with `rebase`. Never `merge`.

## When to Use

Any time work touches a git repository: starting a task, staging, committing, syncing with
`master`, resolving conflicts, undoing something, or handing a branch off for review.

## 1. The Main Branch

Default to `master`. `main` exists in a minority of repos, so detect it rather than assume:

```bash
# Authoritative: what the remote says HEAD points at
git remote show origin | sed -n 's/.*HEAD branch: //p'

# Offline fallback
git symbolic-ref --short refs/remotes/origin/HEAD | sed 's|^origin/||'
```

Store the answer for the session and use it everywhere below. In the examples that follow,
`master` means "the branch you just detected".

Never commit directly to it, never force-push it, never rewrite its history.

## 2. Branch Naming

```
<prefix>/<JIRA-KEY>[-N]
```

| Prefix    | Use for                                            |
| --------- | -------------------------------------------------- |
| `feature/`| Tasks: new functionality, changes to behavior       |
| `bugfix/` | Bug fixes                                          |
| `ops/`    | Setup, configuration, infrastructure, CI, tooling   |

The Jira key follows the prefix verbatim, uppercase, exactly as it appears in the tracker —
project code, hyphen, number. Project codes vary in length and issue numbers vary in
magnitude; both are fine.

```
feature/ABC-123
bugfix/TT-7798690
ops/ABC-456
```

Need a second branch for the same task (the work splits, or the first branch is already in
review)? Append an incrementing suffix. Do not invent descriptive suffixes.

```
feature/ABC-123      ← first branch
feature/ABC-123-2    ← second
feature/ABC-123-3    ← third
```

Nothing else goes in the name. No description, no author, no date. The Jira key is the
pointer to all of that.

```
# Wrong
feature/add-user-validation      ← no task key
feature/abc-123                  ← wrong case
feature/ABC-123-user-validation  ← suffix is for numbering, not description
ABC-123                          ← no prefix
hotfix/ABC-123                   ← not one of the three prefixes; use bugfix/
```

### Creating a branch

Always branch from an up-to-date main branch, never from whatever happens to be checked out:

```bash
git switch master
git pull --rebase
git switch -c feature/ABC-123
```

If there is uncommitted work in the way, commit it (rule 4 — commits are cheap) or
`git stash push -m "ABC-123: wip"` before switching.

## 3. Commit Messages

```
<JIRA-KEY>: <what changed and why, in English>
```

Hard requirements:

- Starts with the task number, then a colon and one space.
- English.
- 100 characters maximum, total, including the task key.
- Describes the point of the change — answers "why", not "which lines moved".

The diff already shows what changed. The message carries the intent that the diff cannot.

```
# Good — states the reason
ABC-6789: reject expired tokens on refresh to close a session hijack window
TT-7798690: cache tenant lookups to cut checkout latency
ABC-123: extract retry policy so both API clients share one backoff config
ABC-456: pin CI runner image to keep builds reproducible

# Bad
fix something                       ← no task key
ABC-123: fix                        ← no information
ABC-123: update UserService.cs      ← restates the diff
ABC-123: изменил валидацию          ← not English
ABC-123: added a check to the validator and also refactored the mapper and updated
the tests and fixed a typo in the config   ← over 100 chars, and it is three commits
```

A body is optional. Use one only when the "why" genuinely does not fit in the subject —
a non-obvious tradeoff, a rejected alternative, a link to context. Keep the subject
within its limit regardless, and separate the body with a blank line.

```bash
git commit -m "ABC-123: switch to optimistic locking to stop lost updates under load" \
           -m "Pessimistic locks held the row across the external call and caused timeouts."
```

Verify before committing:

```bash
git diff --staged                                    # is this one logical change?
git diff --staged | grep -niE 'password|secret|api_key|token|BEGIN .*PRIVATE KEY'
```

## 4. When to Commit

Commit the moment a logically coherent group of changes is complete.

A commit here is **not** a release candidate. It does not have to compile. It does not have
to pass tests. It has two jobs:

- Group changes that belong together, so history is readable.
- Be a restore point, so a wrong turn costs one commit instead of an afternoon.

```
Work pattern:
  finish a coherent group of changes → commit → next group

Not this:
  change everything for two days → one enormous commit
```

Green build is a property of the branch when it goes for review, not of every commit inside it.
So commit the half-finished refactor before starting the risky part. Commit the failing test
that reproduces the bug, then commit the fix.

What still belongs in separate commits:

- Formatting or mechanical rename, apart from behavior changes. A rename touching 40 files
  buries the three lines that matter.
- Unrelated concerns. Two tasks in one commit cannot be reverted independently.
- Generated output, apart from the source that generates it, when practical.

```bash
# Good: separable, each revertible on its own
ABC-123: extract validation into a shared helper for reuse by the import path
ABC-123: add phone number validation to registration

# Bad: one commit, cannot revert half of it
ABC-123: extract validation, add phone validation, reformat module
```

Stage precisely. When the working tree holds more than one logical group, split it:

```bash
git add -p                    # stage selected hunks
git add src/validation.cs     # or stage by path
git commit -m "ABC-123: ..."
```

Never `git add .` without reading `git status` first.

## 5. Rebase, Never Merge

**Never merge the main branch into a task branch.** Bringing `master` up to date under your
work is always a rebase.

```bash
# Correct
git switch feature/ABC-123
git fetch origin
git rebase origin/master

# Forbidden
git merge master              # ✗
git pull                      # ✗ implicit merge when not configured to rebase
```

Why: a task branch should read as a straight line of your commits on top of current `master`.
Merge commits from `master` interleave someone else's history into your branch, make the diff
against `master` noisy, and make individual commits hard to revert or cherry-pick.

Configure git so no one has to remember:

```bash
git config pull.rebase true                 # per repo
git config --global pull.rebase true        # or once, everywhere
```

Rebase early and often. A branch rebased daily has small, comprehensible conflicts. A branch
rebased after two weeks has one large, dangerous one.

### Pushing a rebased branch

Rebasing rewrites your commits, so the next push to your own task branch is non-fast-forward.
Use the lease — it refuses to overwrite commits you have not seen:

```bash
git push --force-with-lease
```

Never `--force`, and never force-push anything but your own task branch. If someone else is
also working on the branch, talk to them first — their commits are what the lease protects.

### Interactive rebase

Cleaning up your own unpushed commits is fine and encouraged: `git rebase -i origin/master`
to squash a `fix typo` into its parent or reorder for readability. Two limits: never rewrite
commits that exist on `master`, and never rewrite shared history someone else has built on.

Do not squash a branch to a single commit as a habit. The logical grouping from rule 4 is
information, and squashing throws it away.

## Conflict Resolution During Rebase

```bash
git rebase origin/master
# CONFLICT (content): Merge conflict in src/Service.cs

git status                    # list unmerged paths
# resolve each file, then:
git add src/Service.cs
git rebase --continue         # repeat per conflicting commit

git rebase --abort            # bail out, branch untouched, try again later
```

During a rebase the sides are inverted from what intuition suggests: `--ours` is the branch
you are rebasing onto (`master`), `--theirs` is your commit being replayed.

```bash
git checkout --ours   path    # take master's version
git checkout --theirs path    # take your version
```

Resolve by understanding both intents, not by picking a side wholesale. Blindly taking
`--theirs` reverts whatever the other person changed on `master`, silently.

Prevention beats resolution: small branches, short lifetimes, frequent rebases, and a word
to whoever else is editing the same files.

## Recovering From Mistakes

```bash
# Wrong message on the last commit (not yet pushed)
git commit --amend -m "ABC-123: correct message"

# Forgot a file in the last commit
git add missed-file && git commit --amend --no-edit

# Undo the last commit, keep the changes staged
git reset --soft HEAD~1

# Discard uncommitted changes in one file
git restore path/to/file

# Back to the last commit, losing uncommitted work
git reset --hard HEAD

# Committed on master by accident — move the commits to a proper branch
git switch -c feature/ABC-123        # branch keeps the commits
git switch master
git reset --hard origin/master       # master back to the remote state

# Rebase went wrong and the branch looks destroyed
git reflog                           # find the pre-rebase HEAD
git reset --hard HEAD@{5}

# Undo something already on master — add a commit, never rewrite
git revert <sha>
```

`git reflog` is the undo history for everything that moves HEAD. Nothing is truly lost for
weeks, so check it before panicking. Note that `reset --hard` and `restore` destroy
uncommitted work irreversibly — commit or stash first if unsure.

## Ownership Boundaries

The agent decides and acts on: branch names within the convention, commit granularity,
commit message wording, staging, rebasing its own branch, and local recovery.

The agent asks the user first before: pushing, opening or updating a review, force-pushing a
branch anyone else touches, deleting a branch, rewriting anything on `master`, or
`reset --hard` over uncommitted work that the user might want.

Never commit unless the user asked for a commit — but when they did, do not stop at one if
the work is several logical groups.

## Anti-Patterns

| Anti-pattern                                      | Do this instead                                            |
| ------------------------------------------------- | ---------------------------------------------------------- |
| `git merge master` into a task branch             | `git rebase origin/master`                                 |
| Committing to `master`                            | Task branch, always                                        |
| Commit message with no Jira key                   | `ABC-123: ...`                                             |
| `git commit -m "fix"`                             | State the reason the change exists                          |
| Branch named `feature/add-login`                  | `feature/ABC-123`                                          |
| Descriptive second branch: `feature/ABC-123-part2`| `feature/ABC-123-2`                                        |
| Waiting for a green build to commit               | Commit the logical group now                               |
| One commit for two days of work                   | One commit per coherent group of changes                    |
| `git add .` blindly                               | `git status`, then `git add -p` or explicit paths          |
| `git push --force`                                | `git push --force-with-lease`, own branch only             |
| Force-pushing `master`                            | Never. `git revert` for anything already there              |
| Formatting mixed into a behavior commit           | Separate commits                                            |
| Committing `.env`, secrets, build output          | `.gitignore`, and grep the staged diff before committing    |

## Verification

Before every commit:

- [ ] On a task branch, not `master`
- [ ] Branch matches `feature|bugfix|ops/JIRA-KEY[-N]`
- [ ] Message starts with the Jira key, in English, under 100 characters
- [ ] Message explains why, not what
- [ ] Staged diff is exactly one logical group of changes
- [ ] No secrets, no build artifacts in the staged diff

Before handing the branch off for review:

- [ ] Rebased onto the current main branch, not merged with it
- [ ] Build and tests pass at the tip of the branch
- [ ] Each commit reads as one deliberate change
- [ ] Pushed with `--force-with-lease` if it was rebased after a previous push
