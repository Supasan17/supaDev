# Cloning only recent history with --depth

A normal clone downloads every commit ever made. For a big, old repository you
often only need the latest files, for example to build it or read the code. A
shallow clone fetches just the last few commits, so it is much faster.

## Commands

| Command | What it does |
|---|---|
| `git clone --depth 1 <url>` | Clone with only the latest commit of the default branch |
| `git rev-parse --is-shallow-repository` | Print `true` if this clone is shallow |
| `git fetch --deepen 2` | Fetch 2 more commits of history |
| `git fetch --unshallow` | Fetch the rest of the history |

## Example: clone fast, get more history later

```
$ git clone --depth 1 https://github.com/<owner>/<repo>.git
$ cd <repo>
$ git log --oneline
703f858 Change 5

$ git fetch --deepen 2
$ git log --oneline
703f858 Change 5
32db2bf Change 4
40274f9 Change 3

$ git fetch --unshallow
$ git rev-parse --is-shallow-repository
false
```

To try this with a repository on your own disk, use a `file://` URL. With a
plain path Git copies everything and warns `--depth is ignored in local clones`.

## Common mistake

Expecting other branches to be there. `--depth` also turns on
`--single-branch`, so the clone only knows about the default branch:

```
$ git switch feature
fatal: invalid reference: feature
```

`--unshallow` brings back history, not branches. Widen what `origin` fetches,
then fetch again:

```
$ git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
$ git fetch origin
$ git switch feature
Switched to a new branch 'feature'
```

Or clone with `--depth 1 --no-single-branch` from the start.
