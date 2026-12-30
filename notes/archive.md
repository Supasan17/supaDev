# Exporting a snapshot with git archive

`git archive` writes the files of one commit, tag or branch to a `.zip` or
`.tar.gz`, without the `.git` folder. Use it to send someone the source of a
release, or to upload a clean copy somewhere, without zipping your working
folder by hand.

## Commands

| Command | What it does |
|---|---|
| `git archive --list` | Show the formats you can use (`tar`, `tgz`, `tar.gz`, `zip`) |
| `git archive -o out.zip HEAD` | Write the current commit to a zip; the format comes from the file name |
| `git archive --format=tar.gz -o out.tar.gz v1.0` | Write a tag as a gzipped tarball |
| `git archive --prefix=proj-1.0/ -o out.zip v1.0` | Put every file inside a top folder in the archive |
| `secret/ export-ignore` in `.gitattributes` | Leave a path out of every archive |

## Example: zip the v1.0 release

```
$ git tag
v1.0
$ git archive --format=zip --prefix=proj-1.0/ -o ../proj-1.0.zip v1.0
$ unzip -l ../proj-1.0.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        0  2026-12-30 21:36   proj-1.0/
       13  2026-12-30 21:36   proj-1.0/app.txt
```

The trailing `/` on `--prefix` matters: without it the file is named
`proj-1.0app.txt` instead of going into a folder.

## Common mistake

Expecting uncommitted work in the archive. `git archive HEAD` reads the
commit, not your working folder, so new or edited files you have not committed
are left out (and ignored files never appear). Commit first, or check with
`git status` that the working tree is clean before you make the archive.
