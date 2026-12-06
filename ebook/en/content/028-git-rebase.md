# Git Rebase

`git rebase` is another way to bring changes from one branch into another. Instead of joining two branches with a merge commit, it moves your commits so that they start from the latest commit of the other branch. You can also use it to clean up your own commits before you share them.

## What rebase does

Say you created a `feature` branch from `dev`. While you work on `feature`, other people add new commits to `dev`:

![Before rebase](https://user-images.githubusercontent.com/54790525/138965417-52f36e80-fbd1-4eaa-8914-1a228988c4f4.png)

When you rebase `feature` onto `dev`, Git takes your commits from `feature` and applies them again, one by one, on top of the latest commit of `dev`:

![After rebase](https://user-images.githubusercontent.com/54790525/138965429-87265772-b89a-4a31-9deb-3a902d885540.png)

Your branch now includes all the new commits from `dev`, and the history is a straight line. The rebased commits get new hashes, because Git creates them again.

## Rebase or merge

Both commands bring the changes from one branch into another. The difference is in the history:

* `git merge` keeps the history exactly as it happened and adds a merge commit that joins the two branches. It never changes existing commits.
* `git rebase` rewrites your commits on top of the other branch. The history is a straight line without merge commits, which is easier to read.

A common approach:

* Use `git rebase` to update your own feature branch with the latest changes from `main`, and to clean up your commits before you open a pull request.
* Use `git merge` (or the merge button in a pull request) to bring a finished feature into `main`.
* Do not rebase commits that other people already use. See the golden rule below.

## Rebasing a feature branch

In the `demo-repo` project, your `newFeature` branch has a commit that `main` does not have, and `main` has a new commit that `newFeature` does not have:

```bash
git log --oneline --graph --all
```

```text
* b62aaac Update README
| * 3d19aa0 Add feature text
|/
* 0f5b36a Add feature1.html
* e16dbce Initial commit
```

Switch to your feature branch and rebase it onto `main`:

```bash
git switch newFeature
git rebase main
```

```text
Successfully rebased and updated refs/heads/newFeature.
```

Check the history again:

```text
* 3ab5cc2 Add feature text
* b62aaac Update README
* 0f5b36a Add feature1.html
* e16dbce Initial commit
```

Your "Add feature text" commit now comes after "Update README", and it has a new hash.

## Conflicts during a rebase

If your commits and the new commits on `main` change the same lines, the rebase stops at the commit with the conflict. For example, someone adds a line to the end of `feature1.html` on `main`, in the same place as your "Add feature text" change:

```bash
git rebase main
```

```text
Auto-merging feature1.html
CONFLICT (content): Merge conflict in feature1.html
error: could not apply 3ab5cc2... Add feature text
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
```

Open the file, fix the conflict markers in the same way as for a merge conflict, and stage the file:

```bash
git add feature1.html
git rebase --continue
```

Git opens your editor with the commit message. Save and close it, and Git goes on with the next commit:

```text
[detached HEAD 6799f25] Add feature text
 1 file changed, 1 insertion(+)
Successfully rebased and updated refs/heads/newFeature.
```

While a rebase is in progress, you have three options:

* `git rebase --continue`: go on after you resolved the conflict and staged the files.
* `git rebase --skip`: leave out the current commit and go on with the next one.
* `git rebase --abort`: stop the rebase and go back to how your branch was before you started.

## Interactive rebase

With an interactive rebase, you can edit your own commits before you share them: change messages, combine small commits, or remove commits. Say you made three commits on `newFeature`:

```text
7117eb2 Add debug notes
7db9345 Fix typo in contact form
f431845 Add contact form
```

To edit the last three commits, run:

```bash
git rebase -i HEAD~3
```

Git opens your editor with a todo list. The oldest commit is at the top:

```text
pick f431845 # Add contact form
pick 7db9345 # Fix typo in contact form
pick 7117eb2 # Add debug notes

# Rebase 6799f25..7117eb2 onto 6799f25 (3 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
#                    commit's log message, unless -C is used, in which case
#                    keep only this commit's message; -c is same as -C but
#                    opens the editor
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
...
```

To change what happens to a commit, replace the word `pick` at the start of its line. The commands you will use most often are:

* `pick`: keep the commit as it is.
* `reword`: keep the commit, but change its message. Git opens the editor for the new message.
* `squash`: combine the commit with the one above it, and edit the combined message.
* `fixup`: combine the commit with the one above it, and keep only the message of the one above.
* `drop`: remove the commit.

For example, to fold the typo fix into the first commit and remove the debug notes, change the list to:

```text
pick f431845 # Add contact form
fixup 7db9345 # Fix typo in contact form
drop 7117eb2 # Add debug notes
```

Save and close the file:

```text
Successfully rebased and updated refs/heads/newFeature.
```

`git log --oneline` now shows one clean commit:

```text
e1463bb Add contact form
6799f25 Add feature text
```

## The golden rule of rebasing

A rebase replaces commits with new ones. If other people already pulled the old commits, their history and yours no longer match, and you create problems for everyone. The rule is:

* Do not rebase commits that other people use, such as commits on `main` or on a shared branch.
* You can rebase your own feature branch, even after you pushed it.

After you rebase a branch that you already pushed, a normal `git push` is rejected because the history changed. Use `--force-with-lease`:

```bash
git push --force-with-lease
```

```text
To github.com:your_username/demo-repo.git
 + db542d0...311a63e newFeature -> newFeature (forced update)
```

Unlike `--force`, the `--force-with-lease` flag refuses to push if someone else pushed new commits to the branch since you last fetched, so you do not delete their work by mistake.

## Pulling with rebase

When your local branch and the remote branch both have new commits, `git pull` needs to know whether to merge or rebase. With `--rebase`, Git fetches the remote commits and replays your local commits on top of them, without a merge commit:

```bash
git pull --rebase
```

```text
From github.com:your_username/demo-repo
   960aba6..c3b9174  main       -> origin/main
Successfully rebased and updated refs/heads/main.
```

To make this the default for every `git pull`, run:

```bash
git config --global pull.rebase true
```

## Wrap-up

Use `git rebase` to keep your feature branches up to date and your history clean, and `git merge` to bring finished work together. Follow the golden rule, and use `git push --force-with-lease` after you rebase a branch you already pushed.
