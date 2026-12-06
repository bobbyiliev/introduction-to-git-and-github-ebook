# Git Log

The `git log` command lists the commits in your project, from the newest to the oldest. Use it to see what changed, when, and by whom.

## Listing your commits

Run the following command in your `demo-repo` folder:

```bash
git log
```

```text
commit fe84bc83e01369118b1b08b8e33065bdd6748b82 (HEAD -> main)
Author: Alex Doe <alex@example.com>
Date:   Tue Dec 1 11:05:00 2026 +0000

    Explain the purpose of the project

commit e87f441dcb7c851d70f7e170232f0c72ce139b90
Author: Alex Doe <alex@example.com>
Date:   Tue Dec 1 10:32:00 2026 +0000

    Describe the project in README.md

commit 64f821ae9519a4482e3aa6f24b42d98a86505590
Author: Alex Doe <alex@example.com>
Date:   Tue Dec 1 10:15:00 2026 +0000

    Add README.md
```

Rundown of the output:

* `commit fe84bc8...`: the commit ID, also called the commit hash. It is unique for each commit. You usually only need the first 7 characters, for example `fe84bc8`.
* `(HEAD -> main)`: `HEAD` points to the commit you are on now, and `main` is the current branch.
* `Author`: who made the commit.
* `Date`: when the commit was made.
* The indented line is the commit message. This is why clear commit messages matter: later, you can see from the log what each commit did.

If the log is long, Git shows it in a pager. Use the arrow keys to scroll and press `q` to exit.

## Showing one line per commit

To see only the short commit ID and the message, add `--oneline`:

```bash
git log --oneline
```

```text
fe84bc8 (HEAD -> main) Explain the purpose of the project
e87f441 Describe the project in README.md
64f821a Add README.md
```

To see only the last few commits, use `-n` with a number:

```bash
git log -n 5
```

## Showing branches as a graph

When your project has more than one branch, this command draws all branches as a graph:

```bash
git log --graph --oneline --all
```

After you create the `newFeature` branch in the Git branches chapter and add a commit on each branch, the output looks like this:

```text
* d7d80e5 (HEAD -> main) Add usage section to README.md
| * 5a0550e (newFeature) Add feature1.html
|/  
* fe84bc8 Explain the purpose of the project
* e87f441 Describe the project in README.md
* 64f821a Add README.md
```

## Seeing the changes in each commit

To see the changes that each commit made, add `-p` (short for `--patch`). Combine it with `-n` to keep the output short:

```bash
git log -p -n 1
```

To see a single commit with its changes, use `git show` with the commit ID:

```bash
git show fe84bc8
```

```text
commit fe84bc83e01369118b1b08b8e33065bdd6748b82
Author: Alex Doe <alex@example.com>
Date:   Tue Dec 1 11:05:00 2026 +0000

    Explain the purpose of the project

diff --git a/README.md b/README.md
index 1007a51..c05507c 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,3 @@
 # Demo Project
 Git helps you track changes.
+This project is used to learn Git.
```

Without a commit ID, `git show` shows the latest commit. To compare your current files with an older commit, use `git diff` with the commit ID, for example `git diff 64f821a`.

## Filtering the log

To see only the commits that changed one file, add the file name. With `--follow`, Git also follows the file if it was renamed:

```bash
git log --follow README.md
```

To see only the commits from one person, use `--author`:

```bash
git log --oneline --author="Alex Doe"
```

You can combine these options, for example `git log --oneline -n 10 --author="Alex Doe"`.

Now you know how to look at your commit history. In the next chapter, you will learn how to keep some files out of Git with a `.gitignore` file.
