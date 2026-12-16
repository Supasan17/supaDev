# Undoing commits

How to take back a commit, depending on whether you have already pushed it.

## Which command

| Situation | Command |
|---|---|
| Wrong message on the last commit, not pushed | `git commit --amend -m "Better message"` |
| Undo the last commit, keep its changes staged | `git reset --soft HEAD~1` |
| Undo the last commit, keep its changes unstaged | `git reset HEAD~1` |
| Undo a commit that is already pushed | `git revert <commit>` |

`reset` and `--amend` rewrite history. `revert` adds a new commit that does the
opposite of the old one, so it is safe on a branch other people use.

## Example: undo a pushed commit

```
$ git log --oneline
2a00812 Add broken config
6fc52e1 Add a second line

$ git revert --no-edit 2a00812

$ git log --oneline
3d574b8 Revert "Add broken config"
2a00812 Add broken config
6fc52e1 Add a second line
```

The broken commit stays in the history, but its change is gone from the files.

## Common mistake

Running `git reset --hard HEAD~1` to undo a commit. It also throws away the
commit's changes and any uncommitted edits to tracked files.

A lost commit can usually be recovered. Find it in `git reflog`, then go back:

```
git reflog
git reset --hard <commit>
```

Uncommitted edits are not in the reflog, so check `git status` before any
`--hard` reset.
