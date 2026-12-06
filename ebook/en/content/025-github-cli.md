# GitHub CLI

The GitHub CLI, `gh`, brings GitHub to your terminal. Git works with commits and branches. `gh` works with the GitHub side: repositories, issues, pull requests and GitHub Actions runs. With it, you can do most of your daily GitHub work without opening the browser.

## Install the GitHub CLI

On Debian and Ubuntu, add the official GitHub CLI package repository and install `gh` with `apt`:

```bash
sudo apt update
sudo apt install wget -y
sudo mkdir -p -m 755 /etc/apt/keyrings
wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh -y
```

On macOS, use Homebrew:

```bash
brew install gh
```

On Windows, use WinGet:

```bash
winget install --id GitHub.cli
```

For other systems, follow the [official installation instructions](https://github.com/cli/cli#installation). The Linux steps above can change over time, so check the [Linux install guide](https://github.com/cli/cli/blob/trunk/docs/install_linux.md) if they do not work.

Check that `gh` is installed:

```bash
gh --version
```

```text
gh version 2.104.0 (2026-11-16)
https://github.com/cli/cli/releases/tag/v2.104.0
```

## Log in to GitHub

Most `gh` commands need access to your GitHub account. Log in with:

```bash
gh auth login
```

`gh` asks a few questions. Choose `GitHub.com`, then your preferred protocol for Git (HTTPS or SSH), and then log in with a web browser:

```text
? Where do you use GitHub? GitHub.com
? What is your preferred protocol for Git operations on this host? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: 1A2B-3C4D
Press Enter to open https://github.com/login/device in your browser...
✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
✓ Logged in as your_username
```

If you choose HTTPS and answer `Yes` to "Authenticate Git with your GitHub credentials", `gh` also sets up Git, so `git push` and `git pull` over HTTPS work without a personal access token.

To see all commands, run `gh help`. The output is long, so here is the first part:

```bash
gh help
```

```text
USAGE
  gh <command> <subcommand> [flags]

CORE COMMANDS
  auth:          Authenticate gh and git with GitHub
  browse:        Open repositories, issues, pull requests, and more in the browser
  codespace:     Connect to and manage codespaces
  discussion:    Work with GitHub Discussions (preview)
  gist:          Manage gists
  issue:         Manage issues
  org:           Manage organizations
  pr:            Manage pull requests
  project:       Work with GitHub Projects.
  release:       Manage releases
  repo:          Manage repositories
  skill:         Install and manage agent skills (preview)

GITHUB ACTIONS COMMANDS
  cache:         Manage GitHub Actions caches
  run:           View details about workflow runs
  workflow:      View details about GitHub Actions workflows
```

Add `--help` to any command to see its options, for example `gh pr create --help`.

## Repositories

If your local `demo-repo` folder is not on GitHub yet, one command creates the GitHub repository, adds it as `origin`, and pushes your commits:

```bash
cd demo-repo
gh repo create demo-repo --public --source=. --push
```

Clone a repository. You only need the owner and the name, not the full URL:

```bash
gh repo clone cli/cli
```

Open the current repository on GitHub in your browser:

```bash
gh browse
```

## Issues

Inside a repository folder, `gh` works with the issues of that repository:

```bash
gh issue list
```

```text
Showing 2 of 2 open issues in your_username/demo-repo

ID  TITLE               LABELS       UPDATED
#2  Add a contact page  enhancement  about 1 day ago
#1  Fix typo in README               about 3 days ago
```

Create a new issue, and view an issue by its number:

```bash
gh issue create --title "Add a footer" --body "Every page needs a footer."
gh issue view 1
```

## Pull requests

After you push a branch, open a pull request for it. `--fill` uses your commit messages for the title and description:

```bash
gh pr create --fill
```

```text
Creating pull request for newFeature into main in your_username/demo-repo

https://github.com/your_username/demo-repo/pull/3
```

Other useful `gh pr` commands:

```bash
gh pr list              # list open pull requests
gh pr checkout 3        # check out pull request 3 locally to test it
gh pr view 3            # show the title, description and status
gh pr checks 3          # show the results of the checks
gh pr merge 3 --squash --delete-branch
```

The last command merges pull request 3 with "Squash and merge" and deletes the branch on GitHub and on your computer.

## GitHub Actions runs

List the latest workflow runs in the repository:

```bash
gh run list
```

```text
STATUS  TITLE              WORKFLOW  BRANCH      EVENT         ID           ELAPSED  AGE
✓       Add feature1 page  CI        newFeature  pull_request  20417263815  14s      about 2 minutes ago
```

Follow a run while it is in progress. `gh` asks you to pick a run and shows each step until the run finishes:

```bash
gh run watch
```

You will learn more about GitHub Actions in a later chapter.

## Summary

* Install `gh` from the official package repository, Homebrew or WinGet.
* Run `gh auth login` once. It can also set up Git for HTTPS.
* Use `gh repo`, `gh issue`, `gh pr` and `gh run` to work with GitHub from the terminal.

For all commands and options, see the [GitHub CLI manual](https://cli.github.com/manual/).
