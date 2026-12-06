# Undoing Changes

Everyone makes mistakes: you edit the wrong file, commit too early, or commit something that breaks the project. Git has a command for each of these situations. This chapter goes from the safest commands to the most risky ones.

## Discard changes in a file

You changed `README.md`, but you do not want to keep the change. `git status` lists the file under "Changes not staged for commit". To put the file back to how it was in the last commit, run:

```bash
git restore README.md
```

Be careful: the changes you discard this way are gone, and Git cannot bring them back.

## Unstage a file

You ran `git add` on a file that should not be in the next commit. To remove it from the staging area, run:

```bash
git restore --staged feature1.html
```

This only unstages the file. Your changes stay in the file, and `git status` shows it under "Changes not staged for commit" again.

## Fix the last commit

You made a commit and then noticed a typo in the message, or a file you forgot to add:

```bash
git commit -m "Add abuot page"
```

Stage the missing file and run `git commit --amend`. The `-m` flag sets a new message:

```bash
git add contact.html
git commit --amend -m "Add about and contact pages"
```

```text
[main 14ac8f4] Add about and contact pages
 Date: Sun Dec 6 20:05:44 2026 +0000
 2 files changed, 2 insertions(+)
 create mode 100644 about.html
 create mode 100644 contact.html
```

To keep the old message, use `git commit --amend --no-edit`. Amending replaces the last commit with a new one, so only amend commits that you have not pushed yet.

## Undo a commit that is already pushed

If you already pushed the commit, other people may have it. Do not remove it from the history. Instead, use `git revert` to create a new commit that undoes its changes:

```bash
git revert HEAD
```

`HEAD` is the last commit. You can also give the hash of any older commit. Git opens your editor with a message like `Revert "Add about and contact pages"`. Save and close it. Output:

```text
[main be15fc2] Revert "Add about and contact pages"
 Date: Sun Dec 6 20:05:46 2026 +0000
 2 files changed, 2 deletions(-)
 delete mode 100644 about.html
 delete mode 100644 contact.html
```

`git log --oneline` now shows both commits:

```text
be15fc2 Revert "Add about and contact pages"
14ac8f4 Add about and contact pages
```

Push the new commit as usual with `git push`. This is the safe way to undo changes on a shared branch.

## Undo local commits with git reset

`git reset` moves your branch back to an older commit and removes the newer commits from the branch. `HEAD~1` means "one commit before the last one", and `HEAD~3` means three commits back. There are three modes:

| Command | Commits | Staging area | Your files |
|---|---|---|---|
| `git reset --soft HEAD~1` | removed | changes stay staged | not changed |
| `git reset HEAD~1` (same as `--mixed`) | removed | changes are unstaged | not changed |
| `git reset --hard HEAD~1` | removed | cleared | changes are deleted |

For example, after a commit called "Add draft page":

```bash
git reset --soft HEAD~1
git status --short
```

```text
A  draft.html
```

The commit is gone, but `draft.html` is still staged. You can change it and commit again. With `git reset HEAD~1`, the file would stay in your folder but not be staged.

Commit the draft page again with `git commit -m "Add draft page"`, so that you can see the next mode.

**Warning:** `git reset --hard` deletes your uncommitted changes, and Git cannot bring them back. Run `git status` first and make sure there is nothing you want to keep:

```bash
git reset --hard HEAD~1
```

```text
HEAD is now at be15fc2 Revert "Add about and contact pages"
```

Only reset commits that you have not pushed. If you reset commits that others already pulled, your history and theirs no longer match. For pushed commits, use `git revert` instead.

## Get lost commits back with git reflog

Git keeps a log of every place your `HEAD` pointed to, called the reflog. If a reset or a rebase went wrong, you can find the old commit there:

```bash
git reflog
```

The newest entries are at the top:

```text
be15fc2 HEAD@{0}: reset: moving to HEAD~1
8e46234 HEAD@{1}: commit: Add draft page
be15fc2 HEAD@{2}: reset: moving to HEAD~1
```

The "Add draft page" commit is at `HEAD@{1}`. To move your branch back to it, run:

```bash
git reset --hard HEAD@{1}
```

```text
HEAD is now at 8e46234 Add draft page
```

The reflog works only for commits. It cannot recover changes that you never committed. By default, Git keeps the entries for lost commits for at least 30 days.

Video demo: [How to undo your last commit in Git](https://www.youtube.com/watch?v=54Hy6KnfbuY)

## Summary

* `git restore <file>`: discard changes in a file.
* `git restore --staged <file>`: unstage a file and keep the changes.
* `git commit --amend`: fix the last commit before you push it.
* `git revert <commit>`: undo a pushed commit with a new commit.
* `git reset --soft`, `--mixed` or `--hard`: remove local commits. Be careful with `--hard`.
* `git reflog`: find commits you lost after a reset.
