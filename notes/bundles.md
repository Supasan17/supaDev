# Moving a repository without a network using git bundle

`git bundle` packs commits and branches into one file. You can copy that file
on a USB stick or attach it somewhere, and the other side can clone or pull
from it as if it were a remote. It is handy when a machine has no access to
GitHub, or for a single-file backup of a repository.

## Commands

| Command | What it does |
|---|---|
| `git bundle create repo.bundle --all` | Pack every branch and tag into one file |
| `git bundle create update.bundle main ^<commit>` | Pack only the commits on `main` after `<commit>` |
| `git bundle verify repo.bundle` | Check the file, and list the commits it needs first |
| `git bundle list-heads repo.bundle` | Show the branches inside the bundle |
| `git clone repo.bundle <dir>` | Make a new repository from a full bundle |
| `git pull update.bundle main` | Bring in new commits from a bundle |

## Example: copy a project to an offline laptop, then send an update

```
$ git bundle create ../repo.bundle --all
$ git bundle verify ../repo.bundle
../repo.bundle is okay
The bundle records a complete history.

# on the other machine
$ git clone repo.bundle proj
$ git -C proj log --oneline
83bc737 Extend app
7c05851 Add app

# later, back on the first machine: only the new commit
$ git bundle create ../update.bundle main ^83bc737

# on the other machine
$ git -C proj pull ../update.bundle main
$ git -C proj log --oneline -1
ec815b1 Add b
```

## Common mistake

Cloning from an update bundle. A bundle made with `^<commit>` leaves out
everything up to that commit, so `git clone update.bundle` fails with
"Repository lacks these prerequisite commits". Run `git bundle verify` to see
what a bundle requires, clone from a full (`--all`) bundle first, and use
update bundles only with `pull` or `fetch` in that clone.
