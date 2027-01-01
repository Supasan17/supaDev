# Checking commits with Git hooks

A hook is a script Git runs at a set moment, such as before a commit is made
or before a push. If the script exits with a non-zero status, Git stops. Hooks
are handy for catching mistakes early, such as a commit subject that breaks the
72-character rule in CONTRIBUTING.md.

## Commands

| Command | What it does |
|---|---|
| `ls .git/hooks` | See the sample hooks every new repository gets |
| `chmod +x .git/hooks/commit-msg` | Make a hook executable (macOS and Linux) |
| `git commit --no-verify` | Skip the `pre-commit` and `commit-msg` hooks once |
| `git config core.hooksPath .githooks` | Run hooks from a folder in the repository |

Common hooks: `pre-commit` (before the message is asked for), `commit-msg`
(gets the message file as `$1`) and `pre-push` (before anything is sent).

## Example: rejecting long subjects

Save this as `.git/hooks/commit-msg`:

```sh
#!/bin/sh
subject=$(head -n 1 "$1")
if [ ${#subject} -ge 72 ]; then
  echo "commit-msg: subject is ${#subject} characters; keep it under 72" >&2
  exit 1
fi
```

```
$ git commit -m "Add a file with a subject line that is far too long to pass the seventy-two rule"
commit-msg: subject is 80 characters; keep it under 72
$ git commit -m "Add a.txt"
[main bf4625f] Add a.txt
```

Git for Windows runs the script with its own `sh`, so the same file works there.

## Sharing hooks

`.git/hooks` is never pushed or cloned, so a hook there only guards your own
copy. To share one, commit it to a folder such as `.githooks/` and have each
person run `git config core.hooksPath .githooks` once after cloning.

## Common mistake

Editing a sample and leaving its name as `commit-msg.sample`. Git only runs a
file named exactly after the hook, so the `.sample` one is silently ignored.
On macOS and Linux the file must also be executable, or Git skips it with a
hint.
