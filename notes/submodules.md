# Including another repository with submodules

A submodule puts one repository inside another, at a fixed commit. Use it when
your project depends on code that lives in its own repository (a shared
library, a theme) and you want to pin exactly which version you use. The outer
repository records only the submodule's URL (in `.gitmodules`) and the commit
it points to, not its files.

## Commands

| Command | What it does |
|---|---|
| `git submodule add <url> <path>` | Clone a repository into `<path>` and record it as a submodule |
| `git submodule status` | Show the commit each submodule is pinned to |
| `git clone --recurse-submodules <url>` | Clone a repository and its submodules in one go |
| `git submodule update --init` | Fetch submodules in a clone made without the flag above |
| `git submodule update --remote` | Move submodules to the latest commit of their branch |
| `git diff --submodule` | List the commits a submodule moved by |

## Example: pin a library, then update it

```
$ git submodule add https://github.com/example/lib vendor/lib
$ git status --short
A  .gitmodules
A  vendor/lib
$ git commit -m "Add lib as a submodule"

# Later, lib gets a new commit
$ git submodule update --remote
Submodule path 'vendor/lib': checked out 'ba79527...'
$ git diff --submodule
Submodule vendor/lib f7a42b6..ba79527:
  > Update lib
$ git commit -am "Update lib submodule"
```

`update --remote` only moves the submodule in your working tree. The new pin
is shared when you commit it, like any other change.

## Common mistake

Cloning with a plain `git clone` and finding `vendor/lib` empty. The submodule
is registered but not fetched. Run `git submodule update --init` (add
`--recursive` if submodules have their own), or clone with
`--recurse-submodules` next time.
