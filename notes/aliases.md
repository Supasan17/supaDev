# Saving typing with aliases

An alias is a short name for a Git command you type often. Git keeps aliases in
its config, so `git st` can mean `git status -s`. Add `--global` to make an
alias work in every repo on your computer; leave it out to keep it to one repo.

## Commands

| Command | What it does |
|---|---|
| `git config --global alias.st "status -s"` | Make `git st` run `git status -s` |
| `git config --global --get-regexp "^alias\."` | List your aliases |
| `git config --global --unset alias.st` | Remove an alias |

Anything after `git st` is passed on, so `git st notes/` runs
`git status -s notes/`.

## Example: a few everyday aliases

```
$ git config --global alias.st "status -s"
$ git config --global alias.lg "log --oneline --graph --decorate"
$ git config --global alias.unstage "restore --staged --"

$ git lg
* 767519d (HEAD -> main) Add line three
* 8f637a2 Add notes

$ git unstage notes.txt
$ git st
 M notes.txt
```

## Common mistake

Leaving out the quotes when the command has more than one word:

```
$ git config --global alias.lg log --oneline
```

Git doesn't complain, but it saves only `log`: `--oneline` is taken as an
extra argument to `git config`, not part of the alias. So `git lg` prints the
full log. Check with `git config --global --get alias.lg`, and set it again
with quotes.
