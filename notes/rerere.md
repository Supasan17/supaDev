# Reusing conflict fixes with rerere

`rerere` ("reuse recorded resolution") remembers how you fixed a merge
conflict. The next time the same conflict shows up, for example when you
rebase a long-lived branch again or redo a merge, Git fills in your earlier fix
for you. It is off by default.

## Commands

| Command | What it does |
|---|---|
| `git config --global rerere.enabled true` | Turn it on for every repository |
| `git rerere status` | List the conflicted files rerere is recording |
| `git rerere diff` | Show the fix you are about to record |
| `git config --global rerere.autoUpdate true` | Also stage files that rerere fixed |

Fixes are kept in `.git/rr-cache`, so they stay on your machine and are not
pushed.

## Example: rebasing the same branch twice

```
$ git config rerere.enabled true
$ git rebase main
CONFLICT (content): Merge conflict in app.conf
Recorded preimage for 'app.conf'
$ echo "port = 8443" > app.conf      # fix it by hand
$ git add app.conf
$ git rebase --continue
Recorded resolution for 'app.conf'.
```

Later the rebase is undone (`git reset --hard ORIG_HEAD`) and run again:

```
$ git rebase main
CONFLICT (content): Merge conflict in app.conf
Resolved 'app.conf' using previous resolution.
$ cat app.conf
port = 8443
```

## Common mistake

Expecting rerere to finish the job. It writes the fix into the file but, unless
`rerere.autoUpdate` is on, leaves it unstaged: `git status` still shows
`UU app.conf` and the rebase waits. Check the file is right (the old fix may
not suit the new code), then `git add` it and continue.
