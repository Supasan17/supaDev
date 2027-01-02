# Adding information to commits with git notes

`git notes` attaches extra text to a commit without changing the commit
itself. The hash stays the same, so you can add a review comment, a test
result or a link to a commit that is already pushed, without rewriting history.

## Commands

| Command | What it does |
|---|---|
| `git notes add -m "text" <commit>` | Attach a note to a commit (fails if it has one) |
| `git notes append -m "text" <commit>` | Add a paragraph to an existing note |
| `git notes show <commit>` | Print a commit's note |
| `git notes list` | List every note and the commit it belongs to |
| `git notes remove <commit>` | Delete a commit's note |
| `git notes --ref=testing add -m "text" <commit>` | Keep notes in a separate list, `refs/notes/testing` |
| `git log --notes=testing` | Show notes from that list in the log |

## Example: recording a review

```
$ git notes add -m "Reviewed by Ben" HEAD~1
$ git notes append -m "Tested on Windows" HEAD~1
$ git log -1 HEAD~1
commit cf0172de6f71903f37b3a69220077a28ba38491f
Author: Ana <ana@example.com>
Date:   Sat Jan 2 08:08:57 2027 +0530

    Add a

Notes:
    Reviewed by Ben

    Tested on Windows
```

`git log` shows notes from `refs/notes/commits` by default. `git log --oneline`
does not show them; use `--format='%h %s%n%N'` to see them in a short log.

## Sharing notes

Notes live in their own refs, not on a branch, so `git push` and `git clone`
leave them out. Push and fetch them by name:

```
$ git push origin 'refs/notes/*'
$ git fetch origin 'refs/notes/*:refs/notes/*'
```

GitHub does not show notes on its commit pages, so they are most useful for
information you read locally.

## Common mistake

Adding notes and expecting a teammate to see them after a normal `git push`.
Nothing about the branch changes, so the push sends nothing and the notes stay
on your machine. Push `refs/notes/*` as shown above.
