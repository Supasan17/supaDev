# Choosing between rebase and merge

Both bring new commits from `main` into your branch. `git merge` joins the two
lines of history with a merge commit. `git rebase` makes new copies of your
commits on top of `main`, so the history reads as one straight line.

## Which one

| Situation | Command |
|---|---|
| Other people use the branch | `git merge main` |
| Only you use the branch and you want a tidy history | `git rebase main` |
| A rebase stopped on a conflict and you have fixed it | `git add <file>`, then `git rebase --continue` |
| You want to give up halfway through a rebase | `git rebase --abort` |

## Example: main moved on while you worked

`main` gained "Fix login" after `feature/search` was started:

```
$ git log --oneline --graph --all
* fa0aca5 Fix login
| * 7be1a53 Add search results
| * 8df34a9 Add search box
|/
* eda7d1b Start app
```

After `git rebase main` on `feature/search`:

```
* 1bbab9b Add search results
* 15befa2 Add search box
* fa0aca5 Fix login
* eda7d1b Start app
```

After `git merge main` instead:

```
*   b75efc3 Merge branch 'main' into feature/search
|\
| * fa0aca5 Fix login
* | 7be1a53 Add search results
* | 8df34a9 Add search box
|/
* eda7d1b Start app
```

The files end up the same. Only the rebase gave your commits new hashes.

## Common mistake

Running `git pull` when a push is rejected after a rebase. GitHub still has the
old commits, so pulling merges them back in and every commit shows up twice. If
the branch is yours alone, replace the old version instead:

```
git push --force-with-lease origin feature/search
```

`--force-with-lease` refuses if the branch on GitHub isn't where your clone last
saw it, so it is safer than `--force`. Never do this to `main`.
