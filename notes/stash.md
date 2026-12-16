# Stashing changes

`git stash` puts unfinished work aside so you can switch branches with a clean
working tree, then bring it back later. Stashes stay on your computer; they are
never pushed.

## Commands

| Command | What it does |
|---|---|
| `git stash push -m "message"` | Put changes to tracked files aside |
| `git stash push -u -m "message"` | Same, and include new (untracked) files |
| `git stash list` | List stashes, newest first |
| `git stash show -p` | Show the newest stash as a diff |
| `git stash pop` | Bring the newest stash back and delete it |
| `git stash apply` | Bring it back but keep the stash |
| `git stash drop` | Delete the newest stash |

## Example: fix something on main halfway through a draft

```
$ git status -s
 M notes.txt
?? todo.txt

$ git stash push -u -m "half-done draft"
$ git switch main
  (make the fix and commit it)

$ git switch docs/draft
$ git stash pop
$ git status -s
 M notes.txt
?? todo.txt
```

## Common mistake

Leaving out `-u`. A plain `git stash` skips new files, so `todo.txt` would stay
in the working tree and follow you to the other branch.

## If pop hits a conflict

Git marks the conflict in the file and keeps the stash. Fix the file, run
`git add <file>`, then delete the stash yourself with `git stash drop`.
