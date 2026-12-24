# Comparing changes with git diff

`git diff` shows how two versions of your files differ. With no arguments it
compares your files with what is staged. Give it two branches and it compares
those, which lets you see what a pull request will contain before you open it.

## Commands

| Command | What it shows |
|---|---|
| `git diff` | Changes you haven't staged yet |
| `git diff --staged` | Staged changes: what the next commit will contain |
| `git diff HEAD` | Both of the above together |
| `git diff main...` | What your branch changed since it left `main` |
| `git diff --stat main...` | Same, as a list of files with line counts |
| `git diff main... -- <file>` | Same, for one file |
| `git diff --word-diff` | Changed words inside a line, not whole lines |

`main...` is short for `main...HEAD`, so it covers commits only. Uncommitted
changes are not in it.

## Example: check a branch before opening a pull request

`main` gained "Add login" after `feature/search` was started:

```
$ git log --oneline --graph --all
* c0bb91f Add login
| * 157f7dd Add search box
|/
* e80e255 Start app

$ git switch feature/search
$ git diff --stat main...
 search.txt | 1 +
 1 file changed, 1 insertion(+)
```

That is the same comparison GitHub shows under "Files changed".

## Common mistake

Using two dots instead of three. `main..` compares the two branches as they are
now, so work that is only on `main` looks as if your branch deleted it:

```
$ git diff --stat main..
 login.txt  | 1 -
 search.txt | 1 +
 2 files changed, 1 insertion(+), 1 deletion(-)
```

Nothing is wrong with the branch, and merging it won't remove `login.txt`. In
`git log` it is the other way round: `git log main..` is the one that lists the
commits only your branch has.
