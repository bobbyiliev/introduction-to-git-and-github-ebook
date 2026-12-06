# Git Stash

Sometimes you are in the middle of a change and need to switch to something more urgent, like a bug fix on another branch. Your work is not ready to commit yet. `git stash` saves your uncommitted changes in a safe place and gives you a clean working directory. Later, you can bring the changes back.

## Stashing your work

Say you added a line to `feature1.html` and have not committed it. To save the change and clean your working directory, run:

```bash
git stash
```

```text
Saved working directory and index state WIP on main: 20d074b Add feature1.html
```

`WIP` stands for "work in progress". If you run `git status` now, it says `nothing to commit, working tree clean`. You can switch branches, fix the bug, and come back later.

## Untracked files and messages

Next, you start a contact page in a new file, `contact.html`. By default, `git stash` saves only changes to files that Git already tracks. New files that you have not added yet (untracked files) stay in your folder. If `contact.html` is your only change, Git has nothing to save:

```bash
git stash push -m "Contact page draft"
```

```text
No local changes to save
```

`git stash push` is the full form of `git stash`, and the `-m` flag adds a message. Messages help you tell stashes apart when you have more than one. To include untracked files, add the `-u` flag:

```bash
git stash push -u -m "Contact page draft"
```

```text
Saved working directory and index state On main: Contact page draft
```

Files listed in `.gitignore` are also left out. To include them as well, use the `-a` (all) flag. The following illustration shows which files each option saves:

![git-stash-options](https://user-images.githubusercontent.com/42696800/136953468-8bbcbc7e-54e3-4927-b3e7-9ebd96db0fe2.png)

## Listing and inspecting stashes

To see all your stashes, run:

```bash
git stash list
```

```text
stash@{0}: On main: Contact page draft
stash@{1}: WIP on main: 20d074b Add feature1.html
```

The newest stash is always `stash@{0}`. To see the changes in a stash, use `git stash show -p` with the stash name:

```bash
git stash show -p stash@{1}
```

```text
diff --git a/feature1.html b/feature1.html
index 3768aca..61cef72 100644
--- a/feature1.html
+++ b/feature1.html
@@ -1 +1,2 @@
 <h1>My First Feature Branch</h1>
+<p>Work in progress</p>
```

## Restoring stashed changes

There are two ways to bring the changes back:

* `git stash pop` applies the stash and then removes it from the list.
* `git stash apply` applies the stash and keeps it in the list. This is useful if you want to apply the same changes to more than one branch.

Without a name, both commands use the newest stash, `stash@{0}`:

```bash
git stash pop
```

To restore an older stash, give its name:

```bash
git stash apply stash@{1}
```

If the stashed changes conflict with your current files, you resolve the conflict the same way as a merge conflict. When `pop` stops with a conflict, Git keeps the stash in the list, so you can remove it yourself afterwards.

## Removing stashes

To delete one stash without applying it, run:

```bash
git stash drop stash@{0}
```

To delete all stashes, run:

```bash
git stash clear
```

Be careful with both commands, as getting dropped changes back is hard.

## Wrap-up

`git stash` lets you put unfinished work aside, switch to another task, and come back to it later. For work that will take more than a short time, a commit on a separate branch is often a better place to keep it.
