# Initializing a Git Project

To track a project with Git, you first turn its folder into a Git repository with the `git init` command. You do this for a brand new project, and also for an existing project that is not in Git yet.

## Create a project folder

In this book you will build a small project called `demo-repo`. Start by creating a new folder for it with the `mkdir` command:

```bash
mkdir demo-repo
```

Then, as you learned in the shell commands chapter, go into the folder with `cd`:

```bash
cd demo-repo
```

Use `ls -a` to check that the folder is empty:

```bash
ls -a
```

```text
.
..
```

The `.` and `..` entries stand for the current folder and its parent folder. They are always there.

## Run `git init`

Now turn the folder into a Git repository:

```bash
git init
```

Output:

```text
Initialized empty Git repository in /home/alex/demo-repo/.git/
```

The `git init` command creates the hidden `.git` folder that you saw in the configuration chapter. Run `ls -a` again and you will see it:

```text
.
..
.git
```

The new repository starts on the `main` branch, because you set `init.defaultBranch` to `main` earlier. If you skipped that step, Git prints a hint and names the branch `master`. You can rename it with `git branch -m main`.

> Note: Run `git init` only once per project. To work on a project that already exists on GitHub, you use `git clone` instead, which is covered in a later chapter.

You now have an empty Git repository. In the next chapter, you will add a file and check the state of your repository with the `git status` command.
