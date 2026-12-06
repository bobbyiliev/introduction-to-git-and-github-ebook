# Git Pull

When other people work on the same project, the repository on GitHub changes often. The `git pull` command gets the new commits from GitHub and adds them to your local branch. It does the opposite of `git push`.

## Making a change on GitHub

To try this out, make a change directly on GitHub:

1. Open your `demo-repo` repository on GitHub and click the `README.md` file.
2. Click the pencil icon (**Edit this file**).
3. Add a line of text to the file.
4. Click **Commit changes**, write a short commit message, and confirm that you commit directly to the `main` branch.

Now GitHub has a commit that your computer does not have. Your local `main` branch is behind the `main` branch on GitHub.

## Git fetch and git pull

There are two commands to get new commits from GitHub:

* `git fetch` downloads the new commits, but does not change your files or your local branch. Use it to see what changed before you add it to your work.
* `git pull` runs `git fetch` and then adds the new commits to your current branch.

Run `git fetch` first:

```bash
git fetch
```

```text
From github.com:your_username/demo-repo
   3a1f9c2..8be4d07  main       -> origin/main
```

`origin/main` is your local copy of the `main` branch on GitHub. Now `git status` tells you that your branch is behind:

```bash
git status
```

```text
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)

nothing to commit, working tree clean
```

To see the new commits and changes before you pull them, run `git log main..origin/main` or `git diff main origin/main`.

Now get the changes with `git pull`:

```bash
git pull
```

```text
Updating 3a1f9c2..8be4d07
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
```

Git moved your `main` branch forward to the new commit, and your `README.md` file now has the line that you added on GitHub. Run `git log` to see the commit.

Because you pushed with `-u` in the last chapter, `git pull` knows which remote and branch to use. Without that link, run `git pull origin main`.

## When both sides have new commits

Often you and someone else both commit to the same branch. Your local branch and the branch on GitHub then have different new commits. Git calls this divergent branches. In this case, `git push` is rejected, as you saw in the last chapter, and `git pull` stops with this message:

```text
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint:
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```

Git wants you to choose how to combine the two sets of commits:

* **Merge** (`pull.rebase false`): Git creates a merge commit that joins both histories. This is the safe default for beginners.
* **Rebase** (`pull.rebase true`): Git puts your local commits on top of the commits from GitHub. The history stays in a straight line. You will learn more about this in the Git rebase chapter.

Set your choice once for all repositories. For example, to merge:

```bash
git config --global pull.rebase false
```

Then run `git pull` again:

```bash
git pull
```

```text
Merge made by the 'ort' strategy.
 README.md | 1 +
 1 file changed, 1 insertion(+)
```

Git may open your editor with a message for the merge commit. Save and close it to finish. Now you can push your work with `git push`. If both sides changed the same lines, Git stops with a merge conflict. You will learn how to fix conflicts in the Git merge chapter.

## Pull before you start work

To avoid divergent branches and conflicts, make a habit of this:

* Run `git pull` before you start working.
* Run `git pull` again before you push, in case someone pushed in the meantime.

Now that you know the basic Git commands, the next chapter explains what Git branches are and how to use them.
