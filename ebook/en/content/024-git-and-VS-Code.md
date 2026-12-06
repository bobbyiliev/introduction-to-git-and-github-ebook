# Git and VS Code

Visual Studio Code (VS Code) is a free code editor with Git support built in. You can stage, commit, switch branches, push, pull and resolve merge conflicts without leaving the editor. It runs the same Git that you use in the terminal, so you can mix both: use the editor for some tasks and the terminal for others.

## Before you start

1. Install VS Code from [code.visualstudio.com/download](https://code.visualstudio.com/download). It runs on Windows, macOS and Linux.
2. Install Git, as shown in chapter 3. VS Code does not include Git.
3. Set your name and email, as shown in chapter 5. Git adds them to every commit, also the commits you make from VS Code.

You can also make VS Code the editor that Git opens for commit messages and other text, instead of Vim or nano:

```bash
git config --global core.editor "code --wait"
```

The `--wait` option tells Git to wait until you close the tab. For this to work, the `code` command must be on your `PATH`. On macOS, open the Command Palette (`Cmd+Shift+P`) and run `Shell Command: Install 'code' command in PATH`.

## Open or clone a repository

If you open a folder that is a Git repository, for example your `demo-repo` folder, VS Code detects it. Open the Source Control view from the Activity Bar on the left, or with `Ctrl+Shift+G`.

To clone a repository, open the Command Palette (`Ctrl+Shift+P` on Windows and Linux, `Cmd+Shift+P` on macOS) and run `Git: Clone`. Paste the repository URL and choose a parent folder. When no folder is open, the Source Control view also shows a `Clone Repository` button.

When you push to GitHub for the first time over HTTPS, VS Code asks you to sign in with your GitHub account in the browser.

## Stage and commit

The Source Control view lists your changed files under `Changes`.

1. Click a file to see a diff of your changes next to the last committed version.
2. Hover over a file and click the `+` icon to stage it. It moves to `Staged Changes`. The `-` icon unstages it again.
3. Type a commit message in the box at the top of the view.
4. Click `Commit`.

VS Code can also suggest a commit message with GitHub Copilot when you click the sparkle icon in the message box. Always read the suggestion and edit it so that it describes your change correctly.

## Branches

The current branch name is shown in the Status Bar in the lower left corner. Click it to open the branch picker. From there you can switch to another branch or choose `Create new branch...`. You can also run `Git: Create Branch...` or `Git: Checkout to...` from the Command Palette.

## Push and pull

After you commit, the Source Control view shows a `Sync Changes` button. It pulls the new commits from GitHub and then pushes yours. The sync icon in the Status Bar shows how many commits are waiting, for example `↑2 ↓1` means two commits to push and one to pull.

For a new branch that does not exist on GitHub yet, the button says `Publish Branch`. Click it to push the branch and set its upstream, like `git push -u origin newFeature`.

If you only want to pull or push, use the `...` (More Actions) menu in the Source Control view.

## Resolve merge conflicts

When a merge or pull causes a conflict, the files appear under `Merge Changes` in the Source Control view. Open a file and VS Code marks each conflict with these actions above it:

* `Accept Current Change`: keep your version.
* `Accept Incoming Change`: keep the other version.
* `Accept Both Changes`: keep both, one after the other.

For larger conflicts, click `Resolve in Merge Editor`. The merge editor shows the incoming changes, your current changes, and the result below them. Pick the parts you want, edit the result if needed, and click `Complete Merge`. This stages the file. When all files are resolved, commit to finish the merge.

## Source Control Graph

Below your changes, the Source Control view shows the Source Control Graph. It draws the commit history of your branch as a graph, including commits on GitHub that you have not pulled yet and local commits that you have not pushed. Click a commit to see which files it changed.

## Pull requests in VS Code

Install the GitHub Pull Requests extension from the Extensions view to work with pull requests and issues inside VS Code. After you sign in, you can create a pull request from your branch, check out a teammate's pull request, review the changes, and leave comments, without opening the browser.

## Commit message template

If your team uses a fixed format for commit messages, you can save it as a template. Create a file called `.gitmessage` in your home folder, for example:

```text
# Title: short summary of the change

# Why is this change needed?

# Co-authored-by: Name <email>
```

Then tell Git to use it:

```bash
git config --global commit.template ~/.gitmessage
```

When you run `git commit` without `-m`, your editor opens with this text. Lines that start with `#` are removed from the final message.

The terminal and VS Code use the same Git repository, so you can choose the tool that fits each task. To learn more, see the [VS Code source control documentation](https://code.visualstudio.com/docs/sourcecontrol/overview) and [Working with GitHub in VS Code](https://code.visualstudio.com/docs/sourcecontrol/github).
