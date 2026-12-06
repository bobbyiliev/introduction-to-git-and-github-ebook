# Git Clone

Often you do not start a project from scratch. You join a team that already has a repository, you contribute to an open source project, or you want your own repository on a new computer. The `git clone` command downloads a full copy of a repository from GitHub to your computer, with all of its files and history.

## Get the repository URL

Open the repository on GitHub and click the green `Code` button. In the `Local` tab, choose how you want to clone the repository and copy the URL:

![Git Clone a Repository](https://user-images.githubusercontent.com/21223421/111689082-3ee7fd00-8834-11eb-966a-d8a3c9e8736e.png)

There are two main types of URL:

* **HTTPS**, for example `https://github.com/your_username/demo-repo.git`. This works on any network. You can clone a public repository without logging in. To push, you need a personal access token, Git Credential Manager, or the GitHub CLI (`gh auth login`). GitHub does not accept your account password for Git.
* **SSH**, for example `git@github.com:your_username/demo-repo.git`. This uses the SSH key that you added to GitHub in chapter 14, so you do not need to type a token.

Use the type that matches how you set up access to GitHub. The examples in this chapter use SSH.

## Clone the repository

Go to the folder where you keep your projects and run `git clone` with the URL:

```bash
git clone git@github.com:your_username/demo-repo.git
```

The output looks like this:

```text
Cloning into 'demo-repo'...
remote: Enumerating objects: 6, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 6 (delta 0), reused 6 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (6/6), done.
```

Git creates a `demo-repo` folder, downloads the repository into it, and switches to the default branch, usually `main`. It also saves the URL as a remote called `origin`, so `git pull` and `git push` know where to go. You can check this with `git remote -v`:

```bash
cd demo-repo
git remote -v
```

```text
origin	git@github.com:your_username/demo-repo.git (fetch)
origin	git@github.com:your_username/demo-repo.git (push)
```

## Clone into a different folder

By default, the folder gets the name of the repository. To use another name, add it at the end of the command:

```bash
git clone git@github.com:your_username/demo-repo.git my-demo
```

```text
Cloning into 'my-demo'...
```

## Shallow clone

Some repositories have a very long history. If you only need the latest version of the files, you can download only the last commit with `--depth 1`:

```bash
git clone --depth 1 https://github.com/cli/cli.git
```

This is faster and uses less disk space, but `git log` shows only one commit. If you need the full history later, run `git fetch --unshallow` inside the folder.

You can also clone with the GitHub CLI using `gh repo clone your_username/demo-repo`. You will learn more about it in the GitHub CLI chapter.

After you clone a repository, you can create a branch, make your changes, commit them and push them. If you do not have permission to push to the repository, for example in an open source project, you need to fork it first and clone your fork. The next chapter shows how.
