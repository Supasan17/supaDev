# Renaming and moving files

Git doesn't record renames. It stores the new file and sees that the old one is
gone, then works out that the content moved. `git mv` renames the file on disk
and stages both halves in one step, so the next commit shows it as a rename.

## Commands

| Command | What it does |
|---|---|
| `git mv old.txt new.txt` | Rename a file and stage the rename |
| `git mv file.txt docs/` | Move a file into another folder |
| `git add -A` | Stage a rename you did outside Git (deleted + new file) |
| `git log --follow -- new.txt` | Show history from before the rename too |

## Example: renaming a file and keeping its history

```
$ git mv todo.txt tasks.txt
$ git status -s
R  todo.txt -> tasks.txt
$ git commit -m "Rename todo to tasks"

$ git log --oneline -- tasks.txt
39c34cb Rename todo to tasks
$ git log --oneline --follow -- tasks.txt
39c34cb Rename todo to tasks
f641b51 Add todo
```

Without `--follow`, `git log` stops at the rename. If you renamed with your
file manager instead, `git status` shows a deleted file and an untracked one;
`git add -A` stages both, and Git shows them as a rename again.

## Common mistake

Changing only the case of a name on Windows or macOS:

```
$ mv List.txt list.txt
$ git status -s
$
```

These systems treat `List.txt` and `list.txt` as the same file, so Git sees no
change and the old name stays in the repo. Use `git mv List.txt list.txt`,
which stages the rename (`R  List.txt -> list.txt`).
