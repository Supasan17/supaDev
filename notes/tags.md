# Marking releases with tags

A tag is a name for one commit, such as `v1.0.0`. Unlike a branch, it doesn't
move when you add commits, so it is how you mark the exact version you
released. An annotated tag (`-a`) also stores who made it, when, and a message.

## Commands

| Command | What it does |
|---|---|
| `git tag -a v1.0.0 -m "First release"` | Tag the current commit |
| `git tag -a v0.9.0 -m "Beta" <commit>` | Tag an older commit |
| `git tag -n` | List tags with their messages |
| `git show v1.0.0` | Show the tag and the commit it points to |
| `git push origin v1.0.0` | Send one tag to GitHub |
| `git tag -d v1.0.0` | Delete the tag on your computer |
| `git push origin --delete v1.0.0` | Delete the tag on GitHub |

## Example: tag a release and carry on working

```
$ git tag -a v1.0.0 -m "First release"
$ git push origin v1.0.0
 * [new tag]         v1.0.0 -> v1.0.0

  (commit "Fix typo")

$ git log --oneline --decorate
7adeeb8 (HEAD -> main) Fix typo
70672f8 (tag: v1.0.0, origin/main) Add login
794fb5b Start app
```

`v1.0.0` stays on "Add login" while `main` moves on. To turn the tag into a
GitHub release, with notes and downloads, use the repository's Releases page or
`gh release create v1.0.0 --verify-tag --notes-from-tag`.

## Common mistake

Expecting `git push` to send tags. It only sends the branch, so the tag stays on
your computer until you push it by name. To see which tags are on GitHub:

```
git ls-remote --tags origin
```

Don't move a tag that is already pushed. Anyone who fetched it keeps the old
one, so the same version would mean two different commits. Make a new tag, such
as `v1.0.1`, instead.
