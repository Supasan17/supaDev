# Trying out a pull request locally

Reading a diff on GitHub is often enough, but sometimes you want to run the
code or look around the files. GitHub keeps every pull request's commits at a
special ref, `refs/pull/<number>/head`, so you can fetch any PR into a local
branch, even one from a fork you never added as a remote.

## Commands

| Command | What it does |
|---|---|
| `gh pr checkout <number>` | Fetch an open PR and switch to a branch for it |
| `git fetch origin pull/<number>/head:pr-<number>` | Same with plain Git: copy PR `<number>` into branch `pr-<number>` |
| `git switch pr-<number>` | Switch to it |
| `git switch main` then `git branch -D pr-<number>` | Clean up when you're done |

`gh pr checkout` uses the PR's own branch name. It only works while that
branch still exists, so for a PR whose branch was deleted after merging, use
the `git fetch` form.

## Example: look at PR #50 after its branch was deleted

```
$ git fetch origin pull/50/head:pr-50
From https://github.com/Supasan17/supaDev
 * [new ref]         refs/pull/50/head -> pr-50

$ git switch pr-50
Switched to branch 'pr-50'

$ git log --oneline -1
29f2a1c Add note on working with remotes and forks

$ git switch main
$ git branch -D pr-50
Deleted branch pr-50 (was 29f2a1c).
```

## Common mistake

Fetching again while you're on the PR branch, to pick up new commits:

```
$ git fetch origin pull/49/head:pr-49
fatal: refusing to fetch into branch 'refs/heads/pr-49' checked out at '...'
```

Git won't move the branch you have checked out under your feet. Switch to
`main` first, then fetch again.
