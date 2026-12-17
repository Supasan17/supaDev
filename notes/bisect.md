# Finding the commit that broke something

`git bisect` finds the commit that introduced a bug. You give it one good
commit and one bad one, and it checks out commits in between for you to test,
halving the range each time. About 1,000 commits takes around 10 tests.

## Commands

| Command | What it does |
|---|---|
| `git bisect start <bad> <good>` | Begin, for example `start HEAD v1.0` |
| `git bisect good` / `git bisect bad` | Mark the commit you just tested |
| `git bisect skip` | Pass over a commit you can't test |
| `git bisect run <command>` | Test automatically: exit code 0 is good, 1 is bad |
| `git bisect log` | Show the marks so far |
| `git bisect reset` | Finish and go back to your branch |

## Example: add.sh gives the wrong answer

`sh add.sh 2 3` should print 5 but prints -1. It worked 7 commits ago.

```
$ git bisect start HEAD HEAD~7
Bisecting: 3 revisions left to test after this (roughly 2 steps)

$ sh add.sh 2 3
5
$ git bisect good

$ sh add.sh 2 3
-1
$ git bisect bad

$ sh add.sh 2 3
5
$ git bisect good
8e0cdcaae445278e8405dd8e380d7c43bb95f306 is the first 'bad' commit

$ git bisect reset
```

Or let Git do the testing, from the same start:

```
$ git bisect run sh -c 'test "$(sh add.sh 2 3)" = 5'
```

## Common mistake

Marking a commit wrongly. Git trusts every mark, so one wrong `bad` makes it
blame an innocent commit. Run the test each time instead of guessing, and look
at the result with `git show <commit>`. If it can't have caused the bug, run
`git bisect reset` and start again.
