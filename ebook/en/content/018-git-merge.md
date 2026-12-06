# Git Merge

When the work on a branch is ready, you merge it into the main branch. Merging takes the commits from one branch and adds them to another, so the new feature becomes part of the main code.

![Merge changes to the main branch](https://user-images.githubusercontent.com/21223421/111697237-fd5c4f80-883d-11eb-9506-4347ba482250.png)

If you followed the previous chapter, your `newFeature` branch is 1 commit ahead of `main`. To get that change into `main`, you merge `newFeature` into `main`.

## Merging a branch

First, switch to the branch that should receive the changes. In this case, that is `main`:

```bash
git switch main
```

Before you merge, you can check what will change with `git diff`:

```bash
git diff main newFeature
```

Then merge the `newFeature` branch:

```bash
git merge newFeature
```

```text
Updating 9539799..1ad3197
Fast-forward
 feature1.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 feature1.html
```

Run `ls` and you will see the `feature1.html` file on `main`. Run `git log` and you will see the commit from the `newFeature` branch.

## Fast-forward and merge commits

Git can merge in two ways, depending on the history of the two branches.

**Fast-forward.** The merge above says `Fast-forward`. Nobody added commits to `main` after you created `newFeature`, so Git only had to move `main` forward to the last commit of `newFeature`. No new commit was created.

**Merge commit.** If both branches have new commits, Git cannot move `main` forward. Instead, it creates a new commit that joins the two branches. For example, create a `footer` branch with one commit, then add a different commit to `main`:

```bash
git switch -c footer
echo "<footer>Demo footer</footer>" > footer.html
git add footer.html
git commit -m "Add footer"
git switch main
echo "A demo project." >> README.md
git commit -am "Update README"
```

Now merge `footer` into `main`:

```bash
git merge footer
```

Git opens your editor with a default commit message, `Merge branch 'footer'`. Save and close the file to finish the merge.

```text
Merge made by the 'ort' strategy.
 footer.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 footer.html
```

The `--graph` flag of `git log` shows how the two branches came together:

```bash
git log --oneline --graph
```

```text
*   e65b5ea Merge branch 'footer'
|\
| * 8f4a82f Add footer
* | 89664a8 Update README
|/
* 1ad3197 Add feature1.html
* 9539799 Initial commit
```

## Resolving conflicts

The merges above went through without problems. In a real project with many people, you will sometimes get a merge conflict. A conflict happens when two branches change the same lines of a file, or when one branch edits a file that the other branch deletes. Git cannot decide which version is correct, so it asks you.

To see a conflict, create a new branch:

```bash
git switch -c conflictDemo
```

Add a line to the end of the `feature1.html` file. The double greater-than sign `>>` adds the text to the end of the file instead of replacing it:

```bash
echo "<p>Conflict Demo</p>" >> feature1.html
```

Commit the change:

```bash
git commit -am "Conflict Demo 1"
```

The `-a` flag stages all files that Git already tracks before it commits, so you do not need a separate `git add`. For new files, you still need `git add`.

Now switch back to `main` and add a different line to the end of the same file:

```bash
git switch main
echo "<p>Conflict: change on main branch</p>" >> feature1.html
git commit -am "Conflict on main"
```

Both branches now changed the same part of `feature1.html`. Try to merge:

```bash
git merge conflictDemo
```

```text
Auto-merging feature1.html
CONFLICT (content): Merge conflict in feature1.html
Automatic merge failed; fix conflicts and then commit the result.
```

Run `git status` to see which files have conflicts:

```bash
git status
```

```text
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   feature1.html

no changes added to commit (use "git add" and/or "git commit -a")
```

Open `feature1.html`, or print it with `cat feature1.html`:

```text
<h1>My First Feature Branch</h1>
<<<<<<< HEAD
<p>Conflict: change on main branch</p>
=======
<p>Conflict Demo</p>
>>>>>>> conflictDemo
```

Git added conflict markers to the file:

* `<<<<<<< HEAD`: the start of the version on your current branch, `main`.
* `=======`: the end of your version and the start of the version from the other branch.
* `>>>>>>> conflictDemo`: the end of the version from the `conflictDemo` branch.

To resolve the conflict, edit the file so that it has the content you want, and remove all the marker lines. In this example, keep both lines:

```text
<h1>My First Feature Branch</h1>
<p>Conflict: change on main branch</p>
<p>Conflict Demo</p>
```

Editors like VS Code highlight conflicts and show buttons to accept the current change, the incoming change, or both.

Then stage the file to mark the conflict as resolved:

```bash
git add feature1.html
git status
```

```text
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   feature1.html
```

Finish the merge with a commit:

```bash
git commit -m "Merge conflictDemo into main"
```

```text
[main 75421cf] Merge conflictDemo into main
```

## Cancelling a merge

If you start a merge and the conflicts are more than you expected, you can stop and go back to how things were before the merge:

```bash
git merge --abort
```

Your branch is back to its state before you ran `git merge`, and you can try again later.

## Wrap-up

Branches and merges let you work on a project together with other people. Pull the latest changes to your local `main` branch often, so that it does not fall behind the remote one and you get fewer conflicts.

Later in this book, you will learn about `git rebase`, another way to bring changes from one branch into another.
