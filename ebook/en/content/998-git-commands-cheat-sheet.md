# Git Cheat Sheet

This page lists the Git commands from this book, grouped by task. Keep it open while you work until the commands become a habit.

## Setup

Set your name and email once per computer. Git adds them to every commit you make.

```bash
git config --global user.name "Alex Doe"
git config --global user.email "alex@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --list
```

Create a short alias for a command you use often:

```bash
git config --global alias.st status
```

## Start a repository

```bash
# Turn the current folder into a Git repository
git init

# Copy a repository from GitHub to your computer
git clone https://github.com/your_username/demo-repo.git
```

## Daily work

```bash
git status                      # see what changed
git diff                        # changes not staged yet
git diff --staged               # changes staged for the next commit
git add README.md               # stage one file
git add .                       # stage all changes in this folder
git commit -m "Add README"      # save the staged changes
git rm old_file.txt             # delete a file and stage the deletion
git mv old_name.md new_name.md  # rename a file and stage the rename
```

## Branches

```bash
git branch                      # list local branches
git branch -a                   # list local and remote branches
git switch -c newFeature        # create a branch and switch to it
git switch main                 # switch to an existing branch
git merge newFeature            # merge newFeature into the current branch
git rebase main                 # replay your branch commits on top of main
git branch -d newFeature        # delete a merged branch
```

Older guides use `git checkout branch_name` and `git checkout -b branch_name`. These still work, but `git switch` does only one job and is easier to read.

Example output of `git branch -a` in a repository with a remote:

```text
* main
  newFeature
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

## Remote repositories

```bash
git remote -v                                                      # list remotes
git remote add origin git@github.com:your_username/demo-repo.git   # connect to GitHub
git push -u origin main         # first push of a branch, sets the upstream
git push                        # push new commits
git fetch                       # download changes without merging them
git fetch --prune               # also remove references to deleted remote branches
git pull                        # fetch and merge into the current branch
git push origin --delete newFeature   # delete a branch on GitHub
```

## Undo changes

```bash
git restore README.md           # discard changes in a file
git restore --staged README.md  # unstage a file, keep the changes
git commit --amend              # change the last commit (before you push it)
git revert a655aac              # new commit that undoes an old commit
git reset --soft HEAD~1         # undo the last commit, keep the changes staged
git reset --hard HEAD~1         # undo the last commit and delete its changes
git reflog                      # list where HEAD has been, to recover lost commits
git push --force-with-lease     # push rewritten history to your own branch
```

Use `git reset --hard` with care, because it deletes changes you have not committed. Do not rebase or reset commits that other people already pulled. Use `git revert` for those instead.

## Inspect history

```bash
git log                         # full commit history
git log --oneline --graph       # short history with branches drawn
git show a655aac                # details and changes of one commit
```

Example output of `git log --oneline --graph` after merging `newFeature` into `main`:

```text
*   2fcf919 Merge branch 'newFeature'
|\
| * a655aac Add feature1.html
* | c4ac37b Update README
|/
* 9388d49 Add README
```

## Stash

```bash
git stash                       # put unfinished changes aside
git stash list                  # list stashed changes
git stash pop                   # bring back the last stash and remove it from the list
git stash apply                 # bring back the last stash and keep it in the list
git stash drop                  # delete the last stash
```

If you want to get better at the command line in general, take a look at this [Linux Command Line Basics course](https://devdojo.com/course/linux-command-line-basics).
