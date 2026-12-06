# Pull Requests

You already know how to merge one branch into another on your own computer. On GitHub, you do this with a pull request (PR). A pull request asks to merge the changes from your branch into another branch, usually `main`, and gives your team a place to review the changes before they are merged. GitLab calls the same thing a merge request.

## Push your branch

1. If you do not have write access to the repository, fork it first, as shown in the previous chapter. Skip this step for your own repositories.

2. Clone the repository (or your fork) and create a new branch:

    ```bash
    git clone git@github.com:your_username/demo-repo.git
    cd demo-repo
    git switch -c newFeature
    ```

3. Make your changes, then stage and commit them:

    ```bash
    git add feature1.html
    git commit -m "Add feature1 page"
    ```

4. Push the branch to GitHub:

    ```bash
    git push -u origin newFeature
    ```

    GitHub prints a link that opens a new pull request for the branch:

    ```text
    Enumerating objects: 4, done.
    Counting objects: 100% (4/4), done.
    Delta compression using up to 8 threads
    Compressing objects: 100% (2/2), done.
    Writing objects: 100% (3/3), 297 bytes | 297.00 KiB/s, done.
    Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
    remote:
    remote: Create a pull request for 'newFeature' on GitHub by visiting:
    remote:      https://github.com/your_username/demo-repo/pull/new/newFeature
    remote:
    To github.com:your_username/demo-repo.git
     * [new branch]      newFeature -> newFeature
    branch 'newFeature' set up to track 'origin/newFeature'.
    ```

## Open the pull request

Open the repository on GitHub. After a push, GitHub shows a yellow banner with your branch name and a `Compare & pull request` button. Click it.

If you do not see the banner, go to the `Pull requests` tab and click `New pull request`:

![Pull request](https://user-images.githubusercontent.com/21223421/111886569-409df600-89d7-11eb-87d5-88c935ef09b2.png)

Then choose the branch to merge into (`base`, usually `main`) and the branch with your changes (`compare`):

![Git Pull Request Compare](https://user-images.githubusercontent.com/21223421/111886583-675c2c80-89d7-11eb-8069-68a086dbc539.png)

Now fill in the pull request:

* **Title**: a short summary of the change, for example "Add feature1 page".
* **Description**: what you changed and why, and how a reviewer can test it. If the pull request fixes an issue, write `Fixes #12` and GitHub closes issue 12 when the pull request is merged.

Click `Create pull request`. If your work is not finished yet, open the menu next to the button and choose `Create draft pull request` instead. A draft pull request cannot be merged until you click `Ready for review`.

## Review and checks

On a team project, add one or more people under `Reviewers`. Reviewers read your changes in the `Files changed` tab, leave comments on single lines, and then approve the pull request or request changes. To answer a comment, reply in the conversation. To change the code, commit and push again to the same branch. The pull request updates by itself.

Many repositories also run automated checks on every pull request, usually with GitHub Actions. They can run tests, check code style, or build the project. You see the result at the bottom of the pull request. A green check mark means the checks passed. You will write your first GitHub Actions workflow in a later chapter.

## Merge the pull request

When the pull request is approved and the checks pass, click the merge button. GitHub offers up to three ways to merge:

* **Create a merge commit**: keeps all commits from your branch and adds a merge commit.
* **Squash and merge**: combines all commits from your branch into one commit on `main`.
* **Rebase and merge**: puts your commits on top of `main` one by one, without a merge commit.

The repository owner decides which options are available. After merging, click `Delete branch` on the pull request page. Then update your local copy and delete the local branch:

```bash
git switch main
git pull
git branch -d newFeature
```

If Git says that the branch is not fully merged, which can happen after `Squash and merge`, use `git branch -D newFeature` instead.

## Create a pull request from the terminal

You can also open a pull request without leaving the terminal, with the GitHub CLI:

```bash
gh pr create --title "Add feature1 page" --body "Adds the first feature page."
```

The GitHub CLI chapter shows more `gh pr` commands.

For a step-by-step guide with more screenshots, see [How to Submit Your First Pull Request on GitHub](https://www.digitalocean.com/community/tutorials/hacktoberfest-how-to-submit-your-first-pull-request-on-github).
