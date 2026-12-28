# Keeping line endings consistent

Windows ends lines with CRLF (`\r\n`), macOS and Linux with LF (`\n`). When
people on different systems edit the same file, a commit can change every line
just by swapping line endings, and a shell script with CRLF fails to run on
Linux. A `.gitattributes` file tells Git which endings to store and check out,
for everyone who clones the repository.

## Commands

| Command | What it does |
|---|---|
| `* text=auto` (in `.gitattributes`) | Store text files with LF; check them out with your system's ending |
| `*.sh text eol=lf` (in `.gitattributes`) | Always check out `.sh` files with LF, even on Windows |
| `git ls-files --eol` | Show each file's ending in the index (`i/`) and working tree (`w/`) |
| `git add --renormalize .` | Re-add tracked files so the new rules apply to them |

## Example: a script committed with CRLF

```
$ git ls-files --eol
i/crlf  w/crlf  attr/                 	notes.txt
i/crlf  w/crlf  attr/                 	run.sh

$ printf '* text=auto\n*.sh text eol=lf\n' > .gitattributes
$ git add .gitattributes
$ git add --renormalize .
$ git commit -m "Normalize line endings"

$ git ls-files --eol
i/lf    w/lf    attr/text=auto        	.gitattributes
i/lf    w/crlf  attr/text=auto        	notes.txt
i/lf    w/crlf  attr/text eol=lf      	run.sh
```

Both files are now stored with LF. On Windows `notes.txt` is still checked
out with CRLF, and `run.sh` gets LF the next time Git writes it, for example
in a fresh clone.

## Common mistake

Adding `.gitattributes` and stopping there. The rules only apply when a file
is next added, so files already committed with CRLF stay that way
(`i/crlf` in `git ls-files --eol`). Run `git add --renormalize .` and commit
the result, ideally as its own commit so the big diff is easy to skip.
