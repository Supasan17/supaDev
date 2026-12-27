# Adding trailers to commit messages

A trailer is a `Key: value` line at the very end of a commit message, after a
blank line. GitHub reads `Co-authored-by:` trailers to show more than one
author on a commit. Other common keys are `Reviewed-by:` and `Signed-off-by:`.

## Commands

| Command | What it does |
|---|---|
| `git commit -m "Subject" --trailer "Co-authored-by: Name <email>"` | Commit and add the trailer, with the blank line, for you |
| `git commit --amend --no-edit --trailer "Reviewed-by: Name <email>"` | Add a trailer to the last commit (not pushed yet) |
| `git log --format='%h %s \| %(trailers:key=Co-authored-by,valueonly)'` | Show each commit with its co-authors |
| `git log -1 --format=%B \| git interpret-trailers --parse` | Print only the trailers Git found in the last commit |

## Example: credit a pair partner

```
$ git commit -m "Add a" --trailer "Co-authored-by: Alex <alex@example.com>"

$ git log -1 --format=%B
Add a

Co-authored-by: Alex <alex@example.com>

$ git log --format='%h %s | %(trailers:key=Co-authored-by,valueonly)'
c180a71 Add a | Alex <alex@example.com>
```

## Common mistake

Putting the trailer straight under the subject, with no blank line:

```
$ git commit -m "Add c
Co-authored-by: Alex <alex@example.com>"

$ git log -1 --format=%B | git interpret-trailers --parse
```

Nothing is printed: Git sees one long subject, not a trailer, and GitHub won't
credit Alex. Fix it with `git commit --amend` and put a blank line before the
trailer, or let `--trailer` add it for you.
