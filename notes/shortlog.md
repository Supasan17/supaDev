# Summarising who did what with git shortlog

`git shortlog` groups commits by author. It is useful for release notes
("what did each person do since the last tag?") and for seeing who has worked
on a repository, including people credited with `Co-authored-by` trailers.

## Commands

| Command | What it does |
|---|---|
| `git shortlog HEAD` | Each author with the subjects of their commits |
| `git shortlog -sn HEAD` | Only a count per author, highest first |
| `git shortlog -sne HEAD` | The same, with email addresses |
| `git shortlog -sn v1.0..HEAD` | Count only the commits since the tag `v1.0` |
| `git shortlog -sn --group=author --group=trailer:co-authored-by HEAD` | Also count co-authored commits |

## Example: counting co-authors

Ana made three commits and Ben made two, one of them with
`Co-authored-by: Ana <ana@example.com>` at the end of its message:

```
$ git shortlog -sn HEAD
     3	Ana
     2	Ben
$ git shortlog -sn --group=author --group=trailer:co-authored-by HEAD
     4	Ana
     2	Ben
```

With both `--group` options, a commit counts once for its author and once for
each co-author, so Ana's total goes up to four.

## Common mistake

Running `git shortlog` with no revision from a script or a pipe. When standard
input is not a terminal, shortlog reads a log from it instead of the
repository, so it waits for input or prints nothing. Always name a revision,
such as `HEAD` or `main`, outside an interactive shell.
