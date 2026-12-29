# Checking out only some folders with sparse-checkout

In a big repository you often work in one or two folders. `git sparse-checkout`
keeps the full history but only puts the folders you choose in your working
tree, so checkouts are faster and the folder is easier to find your way in.
Files at the top level of the repository are always checked out.

## Commands

| Command | What it does |
|---|---|
| `git clone --filter=blob:none --sparse <url>` | Clone with only top-level files checked out, and fetch file contents on demand |
| `git sparse-checkout set <dir>...` | Check out exactly these folders (replaces the list) |
| `git sparse-checkout add <dir>...` | Add folders to the list |
| `git sparse-checkout list` | Show the folders that are checked out |
| `git sparse-checkout disable` | Check out everything again |

## Example: work only on the docs and web folders

```
$ git clone --filter=blob:none --sparse https://github.com/example/mono
$ cd mono
$ ls
README.md

$ git sparse-checkout set docs
$ git sparse-checkout add web
$ git sparse-checkout list
docs
web
$ ls
README.md  docs  web
```

`api/` is still in every commit and in `git log`; it is just not written to
disk. Commits you make still record the whole tree, so nothing in `api/` is
deleted.

## Common mistake

Running `set` to add a second folder. `set` replaces the list, so
`git sparse-checkout set web` after `set docs` removes `docs` from your
working tree. Use `add` to grow the list, and `list` to check what you have.
