# Git Configuration

The first time you use Git on a computer, you need to tell it who you are and set a few defaults. You only do this once per computer.

You will configure:

* Your name and email address, which Git adds to every commit
* The default branch name for new repositories
* The text editor Git opens when it needs you to type a message
* How `git pull` combines changes

All of this is done with the `git config` command.

## Your name and email

Set the name and email address that will appear in your commits:

```bash
git config --global user.name "Alex Doe"
git config --global user.email "alex@example.com"
```

> Tip: Use the same email address that you use for your GitHub account. GitHub uses it to link your commits to your profile.

## The default branch name

When you create a new repository with `git init`, Git creates a first branch. Today the common name for this branch is `main`, and GitHub uses `main` for new repositories too. Older repositories often use `master`. To make sure your local repositories match GitHub, run:

```bash
git config --global init.defaultBranch main
```

You will learn more about branches later in this book.

## Your editor

Some Git commands open a text editor, for example when you run `git commit` without a message. `nano` is the easiest choice for beginners:

```bash
git config --global core.editor nano
```

To use `vim` instead, replace `nano` with `vim`. To use Visual Studio Code, run the command below. The `--wait` flag tells Git to wait until you close the file in VS Code.

```bash
git config --global core.editor "code --wait"
```

## How `git pull` combines changes

When your branch and the branch on GitHub both have new commits, `git pull` needs to know how to combine them. If you have not told it, Git stops and asks you to choose. To use the default merge behavior, run:

```bash
git config --global pull.rebase false
```

The chapter about `git pull` explains this setting and the other options.

## Check your configuration

To see all of your settings and the file each one comes from, run:

```bash
git config --list --show-origin
```

Example output:

```text
file:/home/alex/.gitconfig	user.name=Alex Doe
file:/home/alex/.gitconfig	user.email=alex@example.com
file:/home/alex/.gitconfig	init.defaultbranch=main
file:/home/alex/.gitconfig	core.editor=nano
file:/home/alex/.gitconfig	pull.rebase=false
```

On macOS and Windows you may see a few more lines that come with your Git installation. To check a single setting, pass its name:

```bash
git config user.name
```

```text
Alex Doe
```

## The `~/.gitconfig` file

The `--global` option stores your settings in a file called `.gitconfig` in your home directory (`C:\Users\your_username\.gitconfig` on Windows). You can view it with the `cat` command:

```bash
cat ~/.gitconfig
```

Example output:

```text
[user]
	name = Alex Doe
	email = alex@example.com
[init]
	defaultBranch = main
[core]
	editor = nano
[pull]
	rebase = false
```

You can edit this file by hand, but the `git config` command is safer because it avoids syntax mistakes.

## Settings for one repository

Settings made with `--global` apply to all of your repositories. Sometimes you want a different setting for one project, for example a work email address. To do that, go into the project folder and run the same command without `--global`:

```bash
git config user.email "alex@work.example.com"
```

Git saves this setting in the `.git/config` file of that repository. It overrides the global setting only for this project.

## The `.git` directory

Each Git repository has a hidden `.git` directory. Git stores the whole history of the project there, together with the repository's own `config` file. You can look inside it with `ls`:

```bash
ls .git
```

Output:

```text
COMMIT_EDITMSG  HEAD  config  description  hooks  index  info  logs  objects  refs
```

You do not need to change anything in this folder by hand. You will create your first repository, and its `.git` directory, with the `git init` command in a later chapter.

Your Git setup is now ready. In the next chapter, you will create a GitHub account.
