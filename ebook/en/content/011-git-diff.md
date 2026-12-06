# Git Diff

The `git status` command shows which files changed, but not what changed inside them. The `git diff` command shows the exact lines that you added or removed, so you can check your work before you commit.

## Seeing unstaged changes

Add a line to the `README.md` file:

```bash
echo "This project is used to learn Git." >> README.md
```

Then run:

```bash
git diff
```

```text
diff --git a/README.md b/README.md
index 1007a51..c05507c 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,3 @@
 # Demo Project
 Git helps you track changes.
+This project is used to learn Git.
```

Rundown of the output:

* `diff --git a/README.md b/README.md`: the file that changed. `a/` is the old version and `b/` is the new version.
* `@@ -1,2 +1,3 @@`: where the change is. In the old version, the part shown starts at line 1 and has 2 lines. In the new version, it starts at line 1 and has 3 lines.
* `+This project is used to learn Git.`: a line that starts with `+` was added. A line that starts with `-` was removed. Lines with no sign are unchanged and only shown for context.

If the output is long, Git shows it in a pager. Use the arrow keys to scroll and press `q` to exit.

## Seeing staged changes

`git diff` only shows changes that are not staged yet. Stage the file:

```bash
git add README.md
```

Now `git diff` prints nothing, because all your changes are staged. To see the staged changes, the ones that go into your next commit, use:

```bash
git diff --staged
```

This shows the same diff as before. Use `git diff HEAD` to see all changes since your last commit, staged and unstaged together.

## Seeing a summary

To see only which files changed and how many lines, add `--stat`:

```bash
git diff --staged --stat
```

```text
 README.md | 1 +
 1 file changed, 1 insertion(+)
```

## Comparing branches

You can also compare two branches. This shows the difference between the latest commit on `main` and the latest commit on `newFeature`:

```bash
git diff main..newFeature
```

You will learn about branches in a later chapter.

## Committing the change

Commit the staged change:

```bash
git commit -m "Explain the purpose of the project"
```

Run `git status` and `git diff` before every commit. They show you exactly what you are about to save, so that no change goes in by mistake.

In the next chapter, you will learn how to see the list of your previous commits.
