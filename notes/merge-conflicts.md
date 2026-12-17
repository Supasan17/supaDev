# Resolving merge conflicts

A conflict happens when two branches change the same lines and Git can't tell
which version you want. Git pauses the merge and leaves the choice to you.

## Commands

| Command | What it does |
|---|---|
| `git status -s` | List changed files; `UU` means both sides edited it |
| `git checkout --ours <file>` | Take the version from the branch you are on |
| `git checkout --theirs <file>` | Take the version from the branch being merged in |
| `git checkout --merge <file>` | Put the conflict markers back and start over |
| `git diff --cached --check` | Find conflict markers left in staged files |
| `git merge --abort` | Cancel the merge and go back to before it |

## Example: both branches changed the port

```
$ git switch feature/port
$ git merge main
CONFLICT (content): Merge conflict in config.txt

$ cat config.txt
<<<<<<< HEAD
port = 8080
=======
port = 5000
>>>>>>> main
```

The top half is your branch, the bottom half is `main`. Edit the file so only
the line you want is left, with all three markers gone:

```
port = 8080
```

Then stage it and finish the merge:

```
$ git add config.txt
$ git diff --cached --check
$ git commit --no-edit
```

## Common mistake

Staging a file that still has markers in it. `git add` only tells Git the
conflict is settled; it doesn't look at the contents. If
`git diff --cached --check` prints `leftover conflict marker`, fix the file and
add it again before you commit.
