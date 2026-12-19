# Working on two branches with worktrees

`git worktree` checks out a second branch in its own folder, next to the one
you already have. Both folders share one repository, so there is no second
clone, and unfinished work in the first folder stays as it is. For a short
interruption, [stashing](stash.md) may be enough.

## Commands

| Command | What it does |
|---|---|
| `git worktree add <folder> <branch>` | Check out an existing branch in a new folder |
| `git worktree add -b <new> <folder> main` | Same, with a new branch started from `main` |
| `git worktree list` | Show every folder and the branch it has checked out |
| `git worktree remove <folder>` | Delete the folder but keep the branch |
| `git worktree prune` | Forget worktrees whose folders are already gone |

## Example: fix a typo while a feature is half done

```
$ git status -s
 M app.py

$ git worktree add -b fix/typo ../app-fix main
$ cd ../app-fix
  (fix the typo)
$ git commit -am "Fix typo"

$ cd ../app
$ git status -s
 M app.py
$ git worktree remove ../app-fix
```

The unfinished change to `app.py` was never touched, and the fix is still on
`fix/typo`, ready to push.

## Common mistake

Deleting the folder by hand. Git still thinks the branch is in use there:

```
$ git branch -D fix/typo
error: cannot delete branch 'fix/typo' used by worktree at '.../app-fix'
```

Run `git worktree prune` to clear it, and use `git worktree remove` next time.
It also refuses to delete a folder with uncommitted or untracked files, which
deleting by hand does not.

A branch can only be checked out in one worktree at a time, and ignored files
such as `.env` are not copied to the new folder.
