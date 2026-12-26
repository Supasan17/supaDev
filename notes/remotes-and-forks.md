# Working with remotes and keeping a fork up to date

A remote is a name for another copy of the repo, such as the one on GitHub.
`git clone` sets one up called `origin`. When you fork someone's project,
`origin` is your fork, and you add a second remote, usually called `upstream`,
for the original so you can bring in its new commits.

## Commands

| Command | What it does |
|---|---|
| `git remote -v` | List remotes and their URLs |
| `git remote add upstream <url>` | Add a remote called `upstream` |
| `git remote set-url origin <url>` | Point a remote at a new URL (repo renamed or moved) |
| `git remote rename upstream src` | Rename a remote |
| `git remote remove upstream` | Forget a remote |
| `git fetch upstream` | Download its commits without changing your branches |

## Example: syncing a fork's main

```
$ git remote add upstream https://github.com/owner/project.git
$ git fetch upstream
 * [new branch]      main       -> upstream/main

$ git log --oneline main..upstream/main
04b66c4 Update readme

$ git switch main
$ git merge --ff-only upstream/main
Fast-forward
$ git push origin main
```

`main..upstream/main` lists commits upstream has that you don't. `--ff-only`
stops if your `main` has commits of its own, instead of making a merge commit.

## Common mistake

Trusting `git status` to say whether you're behind the original project:

```
$ git status -sb
## main...origin/main
```

`status` only compares with the branch you track, here your fork on `origin`.
It says nothing about `upstream`. Run `git fetch upstream`, then
`git log main..upstream/main` to see what you're missing.
