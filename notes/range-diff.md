# Comparing two versions of a branch with range-diff

After you rebase, squash or reword commits, `git diff` between the old and new
branch is noisy because it also shows everything that changed on `main`.
`git range-diff` instead matches each old commit with its new version and shows
only what changed in each one. Use it to check a rebase didn't break anything,
or to see what someone changed when they force-pushed a pull request branch.

## Commands

| Command | What it does |
|---|---|
| `git branch old-feature` | Keep the old version under a name before you rewrite it |
| `git range-diff main old-feature feature` | Compare the commits of each version on top of `main` |
| `git range-diff main feature@{1} feature` | Same, right after a single rebase, using the reflog instead of a saved branch |

In the output, `=` means the commit is the same, `!` means it changed (the
diff below it shows how), `<` means it was dropped and `>` means it is new.

## Example: rebase and reword

```
$ git branch old-search
$ git rebase main
$ git commit --amend -m "Show search results in a list"
$ git range-diff main old-search feature/search
1:  7f0aae4 = 1:  2a71f21 Add search page
2:  7a2b7b0 ! 2:  7fe5ad5 Show search results
    @@ Metadata
      ## Commit message ##
    -    Show search results
    +    Show search results in a list
```

The first commit only moved onto the new `main`, so it shows `=`. The second
changed its message and nothing else.

## Common mistake

Using the short form `git range-diff feature@{2}...feature`. It finds the
common base itself, which is the old `main`, so commits that came in from
`main` during the rebase are listed as new (`-: ------- > 1: Add news page`)
as if you had written them. Give the base explicitly, as in
`git range-diff main old-search feature/search`, to see only your own commits.
