# Git Branches

So far, you have worked only on the `main` branch, which Git creates for you in a new repository. In this chapter, you will learn what branches are, why you need them, and how to create, switch, rename and delete them.

The Git documentation describes a branch as a lightweight, movable pointer to a commit. In practice, a branch lets you work on a new feature or a bug fix without affecting the `main` branch.

Each new feature or bug fix can live on its own branch. Once the change is ready and tested, you merge the branch into `main`. You will learn about merging in the next chapter.

The following illustration shows a few branches. It looks like a tree, which is where the term branching comes from:

![Git Branches](https://user-images.githubusercontent.com/21223421/111696461-03056580-883d-11eb-82c4-7f8d926629e6.png)

The image shows 3 branches:

* The main branch
* New Branch 1
* New Branch 2

The main branch is the default branch that you already know. The other two branches are two new features in progress. One developer could be working on a contact form on branch 1, while another developer works on a registration form on branch 2.

With separate branches, both developers can work on the same project at the same time without getting in each other's way.

## Creating a new branch

Make sure that you are in your `demo-repo` folder. To create a new branch called `newFeature` and switch to it, run:

```bash
git switch -c newFeature
```

```text
Switched to a new branch 'newFeature'
```

The `-c` flag stands for "create". Without it, `git switch` only switches to a branch that already exists. You can also create a branch without switching to it with `git branch newFeature`.

To check which branch you are on, run:

```bash
git branch
```

```text
  main
* newFeature
```

There are 2 branches: `main` and `newFeature`. The star `*` marks the branch you are on.

To switch back to the `main` branch, run:

```bash
git switch main
```

If you run `git branch` again, the star is now next to `main`:

```text
* main
  newFeature
```

## git switch and git checkout

Older guides and many answers online use `git checkout newFeature` and `git checkout -b newFeature`. These commands still work. The problem is that `git checkout` does many different things: it switches branches, but it also restores files and moves to old commits. To make this less confusing, Git added two commands with one job each: `git switch` for branches and `git restore` for files. This book uses `git switch`.

A useful shortcut is the dash. It takes you back to the branch you were on before, so you can move between two branches without typing their names:

```bash
git switch -
```

## Making changes on the new branch

Switch to the `newFeature` branch:

```bash
git switch newFeature
```

Create a new file with some demo content:

```bash
echo "<h1>My First Feature Branch</h1>" > feature1.html
```

This writes the `<h1>My First Feature Branch</h1>` string to a new file called `feature1.html`.

Stage the file and commit the change:

```bash
git add feature1.html
git commit -m "Add feature1.html"
```

```text
[newFeature eb0cf72] Add feature1.html
 1 file changed, 1 insertion(+)
 create mode 100644 feature1.html
```

The new `feature1.html` file exists only on the `newFeature` branch. Switch to `main` and list the files:

```bash
git switch main
ls
```

```text
README.md
```

The file is not there, and `git log` on `main` does not show the new commit. Run `git switch -` to go back to `newFeature`, and the file is back.

## Comparing branches

To see the commits that are on `newFeature` but not on `main`, use two dots:

```bash
git log --oneline main..newFeature
```

Read `main..newFeature` as "what `newFeature` has that `main` does not".

```text
eb0cf72 Add feature1.html
```

If you swap the names, `git log newFeature..main` shows the commits on `main` that are not on `newFeature`. In this case, there are none.

To see the changes made on `newFeature` since it was created from `main`, use three dots with `git diff`:

```bash
git diff main...newFeature
```

```text
diff --git a/feature1.html b/feature1.html
new file mode 100644
index 0000000..3768aca
--- /dev/null
+++ b/feature1.html
@@ -0,0 +1 @@
+<h1>My First Feature Branch</h1>
```

This is the same diff you would see in a pull request on GitHub. Changes made on `main` after the branch was created are not included.

## Renaming a branch

If you gave a branch the wrong name, or the name is not clear enough, you can rename it:

```bash
git branch -m old-branch-name new-branch-name
```

To rename the branch you are currently on, give only the new name:

```bash
git branch -m new-branch-name
```

Run `git branch` again to see the new name.

## Deleting a branch

To delete a branch, switch to another branch first and then run:

```bash
git branch -d newFeature
```

The `-d` flag deletes the branch only if its commits are already merged. If they are not, Git stops you:

```text
error: the branch 'newFeature' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D newFeature'
```

This protects you from losing work. If you are sure that you do not need those commits, use the capital `-D` flag to force the delete:

```bash
git branch -D newFeature
```

Do not delete `newFeature` now, as you will merge it in the next chapter.

## Remote branches

The commands above only change your local repository. If you pushed a branch to GitHub, it also exists on the remote. To list both local and remote branches, use the `-a` flag:

```bash
git branch -a
```

```text
* main
  newFeature
  remotes/origin/main
  remotes/origin/newFeature
```

To delete a branch on GitHub, run:

```bash
git push origin --delete name_of_the_branch
```

When other people delete branches on GitHub, for example after a pull request is merged, your local repository still lists them under `remotes/origin/`. To remove these old references, run the following command. In this example, a `bugFix` branch was deleted on GitHub:

```bash
git fetch --prune
```

```text
From github.com:your_username/demo-repo
 - [deleted]         (none)     -> origin/bugFix
```

This removes only the remote references. Your own local branches stay as they are.

## Wrap-up

Your `newFeature` branch is now 1 commit ahead of `main`. In the next chapter, you will learn how to merge it into `main`.

Older repositories often use `master` as the name of the default branch. Since October 2020, new repositories on GitHub use `main`. Git itself still uses `master` for `git init` unless you set `init.defaultBranch`, as shown in the Git configuration chapter, and Git 3.0 will switch to `main`. The commands in this book work the same way with both names.
