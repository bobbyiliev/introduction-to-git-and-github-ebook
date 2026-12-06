# Forking in Git

A fork is your own copy of someone else's repository, stored under your GitHub account. In most open source projects, only the maintainers can push to the repository. Other people fork it, push their changes to the fork, and then open a pull request to the original project. Forking is a GitHub feature, not a Git command.

If you clone a repository that you do not have access to and try to push to it, you get an error like this:

```text
ERROR: Permission to octocat/Spoon-Knife.git denied to your_username.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

The examples in this chapter use [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife), a repository that GitHub keeps for practicing forks.

## Fork a repository on GitHub

Open the repository in your browser and click the `Fork` button at the top right:

![Fork a repository](https://user-images.githubusercontent.com/21223421/111687243-bcab0900-8832-11eb-8e56-56ad301a473d.png)

GitHub opens the "Create a new fork" page. Choose your account as the owner, keep the repository name, and click `Create fork`. After a few seconds, you have a copy of the repository at `github.com/your_username/Spoon-Knife`.

## Clone your fork

Clone your fork, not the original repository, because your fork is where you can push:

```bash
git clone git@github.com:your_username/Spoon-Knife.git
cd Spoon-Knife
```

## Add the upstream remote

Your clone has one remote, `origin`, which points to your fork. Add a second remote called `upstream` that points to the original project, so you can get its new changes:

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

```text
origin	git@github.com:your_username/Spoon-Knife.git (fetch)
origin	git@github.com:your_username/Spoon-Knife.git (push)
upstream	https://github.com/octocat/Spoon-Knife.git (fetch)
upstream	https://github.com/octocat/Spoon-Knife.git (push)
```

## Fork and clone with the GitHub CLI

If you use the GitHub CLI, one command forks the repository, clones your fork, and adds the `upstream` remote for you:

```bash
gh repo fork octocat/Spoon-Knife --clone
```

```text
✓ Created fork your_username/Spoon-Knife
Cloning into 'Spoon-Knife'...
✓ Cloned fork
```

## Keep your fork up to date

The original project keeps changing after you fork it. Your fork does not update by itself. To bring the new changes into your local `main` branch, fetch from `upstream` and merge:

```bash
git fetch upstream
```

```text
From https://github.com/octocat/Spoon-Knife
 * [new branch]      main             -> upstream/main
```

```bash
git switch main
git merge upstream/main
git push origin main
```

The last command updates your fork on GitHub as well.

You can also update the fork on the GitHub website. Open your fork and click `Sync fork`, then `Update branch`. After that, run `git pull` on your local `main` branch.

A good habit is to keep `main` in your fork as a clean copy of the original project and to make your own changes on separate branches. Then syncing never causes conflicts on `main`.

Now that you have a fork with your changes, the next step is to send those changes to the original project with a pull request.
