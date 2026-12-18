# Copying a commit with cherry-pick

`git cherry-pick` takes the change made by one commit on another branch and
applies it as a new commit on the branch you are on. It is useful when you need
one fix from a branch without merging the whole branch.

## Commands

| Command | What it does |
|---|---|
| `git cherry-pick <commit>` | Apply that commit's change as a new commit here |
| `git cherry-pick -x <commit>` | Same, and add "(cherry picked from commit ...)" to the message |
| `git cherry-pick <a> <b>` | Apply several commits, in that order |
| `git cherry-pick --continue` | Carry on after fixing a conflict and running `git add` |
| `git cherry-pick --abort` | Give up and go back to where you started |

## Example: take one fix from a feature branch

```
$ git log --oneline feature/login
bac85c3 Fix typo in readme
2b20639 Add login form
8b6e3e3 Start app

$ git switch main
$ git cherry-pick -x bac85c3
[main 41c048b] Fix typo in readme
 1 file changed, 1 insertion(+)

$ git log --oneline
41c048b Fix typo in readme
8b6e3e3 Start app
```

The typo fix is now on `main`, but "Add login form" is not.

## Common mistake

Expecting the copy to be the same commit. It gets a new hash (`41c048b`, not
`bac85c3`), so if you later merge `feature/login` as well, the history shows the
same change twice. Use `-x` so the message says where the copy came from, and
prefer a merge when you want the whole branch.
