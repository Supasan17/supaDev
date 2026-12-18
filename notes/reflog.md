# Finding lost work with reflog

`git reflog` lists every place `HEAD` has pointed to on your computer: each
commit, checkout, reset, merge and rebase. If a commit seems lost after a
`reset --hard` or a deleted branch, it is usually still listed there.
([Undoing commits](undoing-commits.md) shows the `reset --hard` case.)

## Commands

| Command | What it does |
|---|---|
| `git reflog` | List recent positions of `HEAD`, newest first |
| `git reflog show <branch>` | Same, for one branch |
| `git show HEAD@{2}` | Look at the commit `HEAD` was on two moves ago |
| `git branch <name> HEAD@{2}` | Make a new branch pointing at that commit |
| `git reset --hard HEAD@{1}` | Move the current branch back to where it just was |

## Example: bring back a deleted branch

```
$ git branch -D docs/draft
Deleted branch docs/draft (was 2a314aa).

$ git reflog -3
b26d6f5 HEAD@{0}: checkout: moving from docs/draft to main
2a314aa HEAD@{1}: commit: Draft note
b26d6f5 HEAD@{2}: checkout: moving from main to docs/draft

$ git branch docs/draft 2a314aa
$ git log --oneline -1 docs/draft
2a314aa Draft note
```

## Common mistake

Treating the reflog as a backup. It only exists in your own clone, is never
pushed, and old entries expire (after 90 days by default, sooner for commits no
branch points to). It also never contains uncommitted changes.

Also note that `HEAD@{1}` means "one move ago" and shifts every time `HEAD`
moves, so read the list again right before you use it, or copy the hash.
