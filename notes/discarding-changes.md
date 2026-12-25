# Discarding local changes

`git restore` throws away edits you haven't committed, and `git clean` deletes
files Git isn't tracking. Use them when an experiment went nowhere and you want
the working tree back the way the last commit left it. To undo something you
already committed, see [Undoing commits](undoing-commits.md) instead.

## Commands

| Command | What it does |
|---|---|
| `git restore <file>` | Put the file back as it is in the last commit |
| `git restore --staged <file>` | Unstage the file; your edits stay in it |
| `git restore --source=HEAD~1 <file>` | Put the file back as it was one commit earlier |
| `git clean -n` | List the untracked files `clean` would delete |
| `git clean -f` | Delete those untracked files |
| `git clean -nd` / `git clean -fd` | Same, and include untracked folders |

## Example: drop a failed edit and a scratch file

```
$ git status -s
 M notes.txt
?? scratch.txt

$ git restore notes.txt
$ git clean -n
Would remove scratch.txt

$ git clean -f
Removing scratch.txt

$ git status -s
  (nothing: the working tree matches the last commit)
```

## Common mistake

Running `git clean -f` without `-n` first. Untracked files have never been
committed, so once `clean` deletes them, Git can't bring them back: not with
`restore`, not with [reflog](reflog.md). The same goes for edits thrown away by
`git restore <file>`. If you might want the work later,
[stash it](stash.md) instead.
