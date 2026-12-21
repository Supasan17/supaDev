# Fetch and pull

`git fetch` downloads new commits from GitHub but changes none of your branches.
`git pull` is a fetch followed by a merge (or rebase) into the branch you are
on. Fetching first lets you see what is coming before it touches your work.

## Commands

| Command | What it does |
|---|---|
| `git fetch` | Update `origin/main` and the other remote branches only |
| `git status -sb` | Show how far you are ahead of or behind `origin/main` |
| `git log --oneline main..origin/main` | List the commits you don't have yet |
| `git pull --ff-only` | Move your branch forward, or refuse if it has diverged |
| `git pull --rebase` | Replay your local commits on top of the new ones |

## Example: catch up after a pull request was merged on GitHub

```
$ git fetch
   8f43885..8c831ed  main       -> origin/main

$ git status -sb
## main...origin/main [behind 1]

$ git log --oneline main..origin/main
8c831ed Add b

$ git pull --ff-only
 1 file changed, 1 insertion(+)
```

## Common mistake

Committing on `main` and then running a plain `git pull`. If someone else also
pushed, your `main` has diverged (`[ahead 1, behind 1]`), and the pull makes a
merge commit you didn't mean to make or stops to ask how to reconcile.
`git pull --ff-only` refuses instead:

```
fatal: Not possible to fast-forward, aborting.
```

Then choose on purpose: `git pull --rebase` to put your commit on top, or move
it to its own branch, which is what CONTRIBUTING.md asks for anyway.
