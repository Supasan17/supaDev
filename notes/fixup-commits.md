# Cleaning up a branch with fixup commits

While you work on a branch you often find a small mistake in an earlier commit.
`git commit --fixup` records the correction and says which commit it belongs
to, and `git rebase --autosquash` later folds it in. For the very last commit,
`git commit --amend` is simpler (see [Undoing commits](undoing-commits.md)).

## Commands

| Command | What it does |
|---|---|
| `git commit --fixup <commit>` | Commit staged changes as a fix for that commit |
| `git rebase --autosquash main` | Fold every fixup on the branch into its commit |
| `git rebase --abort` | Cancel if the rebase stops on a conflict |

Before Git 2.44, `--autosquash` only works together with `-i`:
`git rebase -i --autosquash main`, then save and close the list it opens.

## Example: fix a typo from two commits ago

```
$ git log --oneline
2bb2ac1 Add search results
90ac30e Add search box
45091ca Start app

  (fix the typo in box.txt)

$ git add box.txt
$ git commit --fixup 90ac30e
[feature/search 440faf6] fixup! Add search box

$ git rebase --autosquash main
$ git log --oneline
cf8b879 Add search results
3b7afb6 Add search box
45091ca Start app
```

"Add search box" now contains the correct text, and the `fixup!` commit is gone.
Both commits on the branch have new hashes.

## Common mistake

Running a plain `git rebase main` and expecting it to fold the fixups. Without
`--autosquash` the `fixup!` commit stays in the history, so check
`git log --oneline main..` before you open a pull request.

Do this before you push. A rebase rewrites commits, so a branch that is already
on GitHub then needs `git push --force-with-lease`, which is only safe if nobody
else uses it ([Choosing between rebase and merge](rebase-vs-merge.md)).
