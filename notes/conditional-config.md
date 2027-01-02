# Using a different identity per folder with includeIf

If you commit to work and personal repositories from the same machine, it is
easy to push a commit with the wrong email address. `includeIf` in your global
`~/.gitconfig` loads an extra config file only for repositories inside a
folder you choose, so each folder gets the right name and email automatically.

## Commands

| Setting or command | What it does |
|---|---|
| `[includeIf "gitdir:~/work/"]` | Apply the section's `path` to every repository under `~/work/` |
| `path = ~/.gitconfig-work` | The file to load when the condition matches |
| `[includeIf "gitdir/i:~/work/"]` | The same, ignoring upper and lower case in the path |
| `git config user.email` | Show the email Git will use in the current repository |
| `git config --show-origin user.email` | Show that email and the file it came from |

## Example: a work email under ~/work

`~/.gitconfig`:

```
[user]
	name = Ana
	email = ana@example.com
[includeIf "gitdir:~/work/"]
	path = ~/.gitconfig-work
```

`~/.gitconfig-work`:

```
[user]
	email = ana@company.example
```

```
$ cd ~/work/app
$ git config --show-origin user.email
file:C:/Users/ana/.gitconfig-work	ana@company.example
$ cd ~/personal/blog
$ git config user.email
ana@example.com
```

The included file is read after the lines above it, so its `user.email` wins.
Put the `includeIf` section at the end of `~/.gitconfig`.

## Common mistake

Leaving off the trailing slash: `gitdir:~/work`. Without it the pattern matches
only a `.git` folder at exactly that path, not the repositories inside
`~/work/`, so Git quietly keeps using your personal email. Always end the
folder with `/`. The condition also only applies inside a repository, so run
`git config user.email` from a repository, not from the folder itself.
