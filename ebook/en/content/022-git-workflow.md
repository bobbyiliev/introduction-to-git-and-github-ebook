# Git Workflow

You now know the main Git commands. This chapter puts them together into the workflow that most teams use every day: each change goes on its own branch and reaches `main` through a pull request.

## The everyday steps

1. Start from an up-to-date `main` branch. Clone the repository with `git clone` the first time, or `git init` for a new project. After that, update it with:

    ```bash
    git switch main
    git pull
    ```

2. Create a branch for your change:

    ```bash
    git switch -c newFeature
    ```

3. Make your changes, for example add a `feature1.html` file.

4. Stage and commit the changes with a clear message:

    ```bash
    git add feature1.html
    git commit -m "Add feature1 page"
    ```

5. Push the branch to GitHub:

    ```bash
    git push -u origin newFeature
    ```

6. Open a pull request from `newFeature` to `main` on GitHub.

7. Wait for the review and the checks. Teammates read your changes and leave comments, and automated checks (for example GitHub Actions) run your tests. If something needs to change, commit and push again to the same branch. The pull request updates by itself.

8. Merge the pull request when it is approved and the checks pass.

9. Delete the branch on GitHub (there is a button on the merged pull request) and on your computer:

    ```bash
    git switch main
    git pull
    git branch -d newFeature
    ```

Then start again from step 2 for the next change.

Older guides use `git checkout -b newFeature` in step 2. It still works and does the same thing as `git switch -c newFeature`.

Practice this flow a few times in your `demo-repo` until the commands feel familiar. The next chapter looks closer at pull requests.
