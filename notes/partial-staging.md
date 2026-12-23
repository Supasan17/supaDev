# Staging part of a file

`git add -p` goes through your changes one block (a "hunk") at a time and asks
whether to stage each one. Use it when one file holds two unrelated changes and
you want them in separate commits.

## Commands

| Command | What it does |
|---|---|
| `git add -p` | Choose hunks to stage from all tracked files |
| `git add -N <file>` | Make a new file visible to `git add -p` |
| `git diff --staged` | Show what the next commit will contain |
| `git diff` | Show what will be left out of it |
| `git restore --staged -p` | Choose hunks to unstage; your files don't change |

At each hunk, answer `y` to stage it, `n` to skip it, `s` to split it into
smaller hunks, `q` to stop, or `?` for the full list.

## Example: commit a spelling fix but not the port change

```
$ git add -p
-port = 8080
+port = 5000
(1/2) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? n
-timout = 30
+timeout = 30
(2/2) Stage this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]? y

$ git status -s
MM config.txt

$ git commit -m "Fix timeout spelling"
$ git status -s
 M config.txt
```

(Unchanged lines are left out of the hunks above.) `MM` means the file has both
staged and unstaged changes. After the commit, the port change is still there,
waiting for its own commit.

## Common mistake

Finishing with `git commit -am "..."` out of habit. `-a` stages every change in
tracked files first, so the hunks you skipped go into the commit too. After
`git add -p`, use `git commit` without `-a`.
