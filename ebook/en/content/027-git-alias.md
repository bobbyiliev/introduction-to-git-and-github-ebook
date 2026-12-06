# Git Alias

If you type the same Git commands many times a day, you can give them short names called aliases. Git has no separate `alias` command. You create aliases with `git config`, and Git saves them in your configuration file.

## Creating aliases

The following commands create three aliases:

```bash
git config --global alias.st status
git config --global alias.sw switch
git config --global alias.lg "log --oneline --graph --all"
```

Now `git st` runs `git status`, and `git sw` runs `git switch`. You can add flags after an alias in the same way as after the full command:

```bash
git sw -c newBranch
```

```text
Switched to a new branch 'newBranch'
```

Use quotes when the alias contains more than one word, like the `lg` alias above. It shows the history of all branches as a graph:

```bash
git lg
```

```text
* 8ac6dc0 Update README
| * 8202fb3 Add feature1.html
|/
* d00ecd4 Initial commit
```

An alias does not replace the original command. `git status` and `git switch` still work as before.

## Where aliases are stored

The `--global` flag saves the aliases in the `.gitconfig` file in your home folder (`~/.gitconfig`). If you open that file, you will see an `[alias]` section:

```text
[user]
	name = Alex Doe
	email = alex@example.com
[alias]
	st = status
	sw = switch
	lg = log --oneline --graph --all
```

You can also edit this file directly to add or change aliases.

## Listing and removing aliases

To list all your aliases, run:

```bash
git config --global --get-regexp alias
```

```text
alias.st status
alias.sw switch
alias.lg log --oneline --graph --all
```

To remove an alias, run:

```bash
git config --global --unset alias.st
```

## Wrap-up

Start with a few aliases for the commands you use most. Other useful ideas are `git config --global alias.unstage "restore --staged"` and `git config --global alias.last "log -1 HEAD"`.
