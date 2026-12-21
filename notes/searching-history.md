# Searching history

When you need to know *when* or *why* something changed, Git can search the
history for you instead of you scrolling through `git log`.

## Commands

| Command | What it finds |
|---|---|
| `git log --oneline -- <file>` | Commits that touched one file |
| `git log --oneline --grep="word" -i` | Commits whose message mentions a word |
| `git log --oneline -S "text"` | Commits that added or removed `text` |
| `git log --oneline -G "regex"` | Commits whose diff has a changed line matching `regex` |
| `git log -L 10,20:<file>` | The history of lines 10 to 20 of a file, with diffs |
| `git blame <file>` | The last commit that changed each line |

## Example: who changed the timeout, and why?

```
$ cat config.txt
timeout = 60
retries = 3

$ git blame -s config.txt
feb2a11 1) timeout = 60
35f75ba 2) retries = 3

$ git log --oneline -L 1,1:config.txt
feb2a11 Raise timeout for slow networks
  (diff: -timeout = 30  +timeout = 60)
9034213 Add config
  (diff: +timeout = 30)
```

`blame` names the commit, and `log -L` shows each earlier version of that line,
so the commit message explains the reason.

## Common mistake

Using `-S` to find a line that was edited. `-S` only lists commits where the
number of times the text appears changed. Changing `timeout = 30` to
`timeout = 60` keeps one `timeout`, so `git log -S timeout` skips that commit.
Use `-G timeout` to see every commit with a changed line that matches.
