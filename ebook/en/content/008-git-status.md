# Git Status

Before you commit or push, you want to know what has changed in your project. The `git status` command shows you which files are new, which are modified, and which are ready to be committed.

## Checking a new repository

Go to the `demo-repo` folder that you created in the last chapter and run:

```bash
git status
```

As this is a new repository, there are no commits and no files yet:

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

## Seeing an untracked file

Create a `README.md` file with a title in it:

```bash
echo "# Demo Project" > README.md
```

This writes the text `# Demo Project` to a new file called `README.md`. Run `git status` again:

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Git sees the new `README.md` file, but it does not track it yet. An untracked file is a file that Git has never been told to save. Git also tells you the next step: use `git add` to start tracking the file.

## The three states of a file

The `git status` output groups your files into sections. You will see these often:

* **Untracked files**: new files that Git does not track yet.
* **Changes not staged for commit**: tracked files that you changed, but did not add with `git add` yet.
* **Changes to be committed**: files that you added with `git add`. They go into the next commit.

Each section also prints a hint with the command you can run next. Read these hints. They often tell you what to do next.

If you prefer a shorter view, use `git status -s`. It prints one line per file, for example `?? README.md` for an untracked file.

You will use `git status` a lot in the next chapters. Run it whenever you are not sure what state your project is in. In the next chapter, you will learn how to track the file with `git add`.
