# Cleaning up merged branches

Deleting a branch on GitHub after a merge doesn't delete your local copy, or
the `origin/...` entry your clone remembers. Both pile up until you remove them.

## Commands

| Command | What it does |
|---|---|
| `git fetch --prune` | Fetch, and forget `origin/...` branches deleted on GitHub |
| `git branch -vv` | List local branches; `gone` means the GitHub one was deleted |
| `git branch --merged main` | List branches whose commits are all in `main` |
| `git branch --no-merged main` | List branches with commits `main` doesn't have |
| `git branch -d <branch>` | Delete a local branch, with a safety check |
| `git branch -D <branch>` | Delete it without the check |
| `git push origin --delete <branch>` | Delete the branch on GitHub |

## Example: tidy up after a pull request was merged

`docs/readme` was merged and deleted on GitHub:

```
$ git switch main
$ git fetch --prune
 - [deleted]         (none)     -> origin/docs/readme
   2c5c191..b08daf8  main       -> origin/main
$ git pull --ff-only

$ git branch -vv
  docs/readme    ded67f6 [origin/docs/readme: gone] Add readme
  feature/search cbfecb0 [origin/feature/search] Add search box
* main           b08daf8 [origin/main] Merge docs/readme

$ git branch --merged main
  docs/readme
* main

$ git branch -d docs/readme
Deleted branch docs/readme (was ded67f6).
```

`feature/search` is not in the `--merged` list, so it stays.

## Common mistake

Trusting `-d` to refuse every unmerged branch. If the branch is fully pushed,
`-d` only warns that it is "not yet merged to HEAD" and deletes it anyway. The
commits are still on GitHub, but check `git branch --no-merged main` first.

The opposite happens after a squash merge. The squashed commit is a new one, so
Git doesn't see the branch as merged and `-d` can refuse with `not fully
merged`. Check that the pull request really was merged, then use `-D`. If you
delete the wrong branch, [the reflog](reflog.md) can bring it back.
