# Git Add

When you create a new file in your project, Git does not track it. The `git add` command tells Git to track a file and puts its current content in the staging area. The staging area holds the changes that go into your next commit.

## Adding a single file

The syntax is:

```bash
git add NAME_OF_FILE
```

Your `demo-repo` project has one file, `README.md`. Add it with:

```bash
git add README.md
```

Run `git status` again:

```bash
git status
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
```

The `README.md` file is now staged. Git lists it as a `new file` under "Changes to be committed", so it goes into your next commit.

## Adding several files

To stage more than one file, list them with a space between each name:

```bash
git add file1.html file2.html file3.html
```

To stage all new and changed files in the current folder and its subfolders, use a dot:

```bash
git add .
```

> Note: `git add .` stages everything, including files you may not want in Git, such as passwords or large generated folders. Run `git status` before you commit, and use a `.gitignore` file to keep these files out. You will learn about `.gitignore` in a later chapter.

## Adding only part of a file

Sometimes you make two unrelated changes and want to commit them separately. With `git add -p` (short for `--patch`), Git shows each change in your tracked files, called a hunk, and asks if you want to stage it. For example, after your first commit, add a line to `README.md` and run:

```bash
git add -p
```

```text
diff --git a/README.md b/README.md
index 9366068..1007a51 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
 # Demo Project
+Git helps you track changes.
(1/1) Stage this hunk [y,n,q,a,d,e,p,P,?]?
```

Type `y` to stage the hunk, `n` to skip it, or `q` to stop. Type `?` to see what the other letters do.

## Unstaging a file

If you staged a file by mistake, you can remove it from the staging area. Your changes in the file stay as they are.

For a file that is already part of an earlier commit, use `git restore --staged`:

```bash
git restore --staged README.md
```

In a new repository that has no commits yet, `git restore --staged` does not work. Use `git rm --cached` instead, as the `git status` hint above shows:

```bash
git rm --cached README.md
```

The `--cached` option is important. It removes the file only from the staging area and keeps it in your folder. Without `--cached`, `git rm` is the command for deleting a file from your project.

Older guides use `git reset HEAD <file>` to unstage, which still works.

If you unstaged `README.md` while trying this out, run `git add README.md` again. With the file staged, you are ready to save it with `git commit`.
