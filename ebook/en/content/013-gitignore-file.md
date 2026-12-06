# Gitignore

Some files in your project should never go into Git. A `.gitignore` file lists these files and folders, so that `git add .` and `git status` skip them.

## What to ignore and why

These are the most common files to keep out of Git:

* **Secrets**: files with passwords, API keys, or database credentials, such as `.env`. Anyone who can see your repository can read them.
* **Dependencies**: folders like `node_modules` (created by `npm install`) or `vendor` (created by `composer install`). They are large, and anyone can create them again from your project files.
* **Build output**: files that a tool generates from your source code, such as `build/` or `dist/`.
* **Logs and temporary files**: for example `*.log` files.
* **OS and editor files**: `.DS_Store` on macOS, `Thumbs.db` on Windows, and editor folders like `.idea/`.

## Creating a .gitignore file

Create a file called `.gitignore` in the main folder of your project, next to `README.md`:

```bash
touch .gitignore
```

Open it in your text editor and add one pattern per line. Here is a sample file:

```text
# Secrets
.env

# Dependencies
node_modules/
vendor/

# Build output
build/
dist/

# Logs
*.log

# OS and editor files
.DS_Store
Thumbs.db
.idea/
```

Commit the `.gitignore` file, so that everyone who works on the project uses the same rules:

```bash
git add .gitignore
git commit -m "Add .gitignore"
```

## Pattern rules

* A line that starts with `#` is a comment.
* `config.php` ignores every file called `config.php`, in any folder.
* `node_modules/` with a slash at the end ignores a folder and everything in it.
* `/config.php` with a slash at the start only ignores the file in the main folder of the project.
* `*` matches any characters, so `*.log` ignores every file that ends with `.log`.
* `**` matches any number of folders, so `logs/**/*.log` ignores `.log` files at any depth in `logs`.
* `!` makes an exception to an earlier rule.

For example, to ignore everything in the `data` folder except `data/README.md`:

```text
data/*
!data/README.md
```

The order matters here. The exception must come after the rule that it changes.

## Using a template

You do not need to write a `.gitignore` file from scratch. GitHub keeps a collection of templates for most languages and frameworks at [github.com/github/gitignore](https://github.com/github/gitignore). When you create a new repository on GitHub, you can also pick one of these templates from the **Add .gitignore** list.

You can also generate a file for the tools that you use, for example Node, Laravel, and macOS together, at [toptal.com/developers/gitignore](https://www.toptal.com/developers/gitignore).

## Ignoring a file that is already committed

A `.gitignore` file only affects files that Git does not track yet. If you already committed a file, adding it to `.gitignore` does nothing. To stop tracking it, remove it from Git but keep it on your computer:

```bash
git rm --cached .env
git commit -m "Stop tracking .env"
```

The `--cached` option removes the file only from Git. The file stays in your folder, and from now on Git ignores it. For a folder, add `-r`, for example `git rm -r --cached node_modules`.

> Warning: If you already pushed a file with a secret, ignoring it now does not remove it from the history. Anyone can still find it in the old commits. Change the secret right away: create a new password or API key and delete the old one. GitHub explains how to remove the file from the history in [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

## Checking why a file is ignored

If a file does not show up in `git status` and you do not know why, use `git check-ignore -v`:

```bash
git check-ignore -v debug.log
```

```text
.gitignore:13:*.log     debug.log
```

The output shows the file that has the rule, the line number, and the pattern that matches. If the file is not ignored, the command prints nothing.

## A global ignore file

Some files come from your own computer or editor, not from the project, for example `.DS_Store` or `.vscode/`. Instead of adding them to every project, you can put them in a global ignore file that Git uses for all your repositories:

```bash
git config --global core.excludesFile ~/.gitignore_global
```

Then add your patterns to the `~/.gitignore_global` file. If you do not set `core.excludesFile`, Git reads the file `~/.config/git/ignore`, if it exists.

For all the rules, see the [gitignore documentation](https://git-scm.com/docs/gitignore). In the next chapter, you will set up a secure way to connect to GitHub.
