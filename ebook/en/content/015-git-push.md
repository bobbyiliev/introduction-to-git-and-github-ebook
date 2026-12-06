# Git Push

Your commits are saved only on your computer until you push them. The `git push` command sends your local commits to a remote repository on GitHub, so that they are backed up and other people can see them.

## Linking your project to GitHub

First, create an empty repository called `demo-repo` on GitHub, as shown in the "Introduction to GitHub" chapter.

Then connect your local project to it. A remote is a name for the URL of another copy of your repository. By convention, the main remote is called `origin`.

If you set up an SSH key in the "Authenticating with GitHub" chapter, use the SSH URL:

```bash
git remote add origin git@github.com:your_username/demo-repo.git
```

If you use HTTPS, use the HTTPS URL instead:

```bash
git remote add origin https://github.com/your_username/demo-repo.git
```

> Note: Change `your_username` to your GitHub username. You can copy both URLs from the green **Code** button on your repository page.

To check which remote is set, run:

```bash
git remote -v
```

```text
origin  git@github.com:your_username/demo-repo.git (fetch)
origin  git@github.com:your_username/demo-repo.git (push)
```

If you added the wrong URL, change it with `git remote set-url origin NEW_URL`.

## Pushing your commits

Push your `main` branch to GitHub:

```bash
git push -u origin main
```

```text
Enumerating objects: 12, done.
Counting objects: 100% (12/12), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (12/12), 1000 bytes | 1000.00 KiB/s, done.
Total 12 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:your_username/demo-repo.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Rundown of the command:

* `origin`: the remote to push to.
* `main`: the branch to push.
* `-u` (short for `--set-upstream`): links your local `main` branch to `main` on `origin`. You only need it the first time. After that, `git push` and `git pull` with no other arguments know where to go.

Git uses the login method that you set up in the "Authenticating with GitHub" chapter. With SSH, Git uses your SSH key. With HTTPS, Git uses a personal access token or the login that Git Credential Manager or `gh auth login` saved for you. GitHub does not accept your account password here.

From now on, push new commits with:

```bash
git push
```

## Checking your repository on GitHub

Open `https://github.com/your_username/demo-repo` in your browser. You will see your `README.md` file and the other files you pushed. Click the commits link above the file list to see your commit history, the same list that `git log` shows.

## Common errors

### No remote

If you run `git push -u origin main` before you add the remote, you get this error:

```text
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

Add the remote with `git remote add` as shown above, then push again. If you got the project with `git clone`, the `origin` remote is already set.

### No upstream branch

If you run `git push` with no arguments the first time, Git does not know where to push:

```text
fatal: The current branch main has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin main
```

Run `git push -u origin main` once to fix this.

### The remote has new commits

If someone else pushed to the same branch, or you changed a file on the GitHub website, your push is rejected:

```text
To github.com:your_username/demo-repo.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:your_username/demo-repo.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

Git protects the commits on GitHub that you do not have yet. Get them first with `git pull`, which you will learn in the next chapter, and then push again.

> Warning: You may see advice to fix this with `git push --force`. A force push replaces the branch on GitHub with your local branch and can delete other people's commits. Do not use it on shared branches. If you ever need to force push, for example on your own branch after a rebase, use `git push --force-with-lease`. It refuses to push if the remote has commits that you have not seen.

Now that your commits are on GitHub, the next step is to get new changes from GitHub to your computer with `git pull`.
