# Ignoring files with .gitignore

A `.gitignore` file lists files Git should leave out of `git status` and
`git add`: secrets, logs, build output. Commit it, so everyone who clones the
repository ignores the same files.

## Patterns

| Pattern | What it ignores |
|---|---|
| `.env` | Any file or folder with that name, at any level |
| `*.log` | Every file ending in `.log` |
| `logs/` | Folders called `logs` and everything in them |
| `/todo.txt` | Only the `todo.txt` next to this `.gitignore` |
| `!keep.log` | Nothing: it brings back a file an earlier line ignored |

The last matching line wins, so put `!` lines after the pattern they undo.

## Commands

| Command | What it does |
|---|---|
| `git check-ignore -v <file>` | Show which line matches the file |
| `git status -s --ignored` | Include ignored files, marked `!!` |
| `git rm --cached <file>` | Stop tracking a file but keep it on your disk |

## Example: find out why a file is ignored

```
$ cat .gitignore
.env
*.log
!keep.log

$ git check-ignore -v debug.log
.gitignore:2:*.log	debug.log
```

Line 2 is the one that matches.

## Common mistake

Adding a file that is already tracked. `.gitignore` only affects untracked
files, so if `.env` was committed earlier, Git keeps showing its changes:

```
$ git status -s
 M .env
$ git rm --cached .env
rm '.env'
$ git commit -m "Stop tracking .env"
```

The old commits still contain the file. If it held a password or key that was
pushed, change that password or key as well.
