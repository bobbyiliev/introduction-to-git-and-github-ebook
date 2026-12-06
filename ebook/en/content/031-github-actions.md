# GitHub Actions basics

GitHub Actions runs tasks for you on GitHub's servers when something happens in your repository. The most common example is to run your tests on every push and every pull request, so you know that a change works before you merge it. These automated runs are the checks that you saw on pull requests in the earlier chapters.

## The parts of a workflow

* **Workflow**: a YAML file in the `.github/workflows` folder of your repository. A repository can have many workflows.
* **`on`**: the events that start the workflow, for example `push`, `pull_request`, a schedule, or a manual start.
* **Jobs**: a workflow has one or more jobs. By default, jobs run at the same time.
* **Runner**: the machine that runs a job. GitHub provides runners with Linux, Windows and macOS. You choose one with `runs-on`.
* **Steps**: each job is a list of steps that run in order. A step either runs a shell command with `run`, or uses a ready-made action with `uses`, for example `actions/checkout` to download your code.

## Your first workflow

In your `demo-repo` folder, create the folder for workflows:

```bash
mkdir -p .github/workflows
```

Then create a file called `.github/workflows/ci.yml` with this content:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the code
        uses: actions/checkout@v7

      - name: List the files
        run: ls -l

      - name: Check that README.md exists
        run: test -f README.md
```

This is what the file does:

* `name: CI` is the name that GitHub shows for the workflow.
* `on` starts the workflow on every push to `main` and on every pull request.
* The `check` job runs on the latest Ubuntu runner.
* The first step downloads your repository into the runner. Without it, the runner has no files.
* The next two steps run shell commands. If a command fails, the step fails and the run is marked as failed. In a real project, this is where you run your tests, for example `npm test`.

The `@v7` part is the major version of the action. Actions get new major versions over time, so check the [actions/checkout releases page](https://github.com/actions/checkout/releases) when you add it to a new project.

Commit and push the workflow like any other file:

```bash
git add .github/workflows/ci.yml
git commit -m "Add CI workflow"
git push
```

```text
[main ac845e7] Add CI workflow
 1 file changed, 19 insertions(+)
 create mode 100644 .github/workflows/ci.yml
```

## See the results

There are three places to see what happened:

* **The Actions tab** of your repository lists every run. Click a run, then the job, to see the output of each step. A green check mark means the run passed, and a red X means it failed.
* **The pull request page** shows the result of the checks at the bottom. The `Details` link opens the log. Repository owners can make passing checks a requirement before a pull request can be merged.
* **The terminal**, with the GitHub CLI:

```bash
gh run list
gh run watch
```

If a run fails, open the log, find the step with the red X, and read its output. Fix the problem, commit, and push again. A new run starts by itself.

## Secrets

Some workflows need a password or token, for example to deploy your site. Never put secrets in the workflow file or anywhere else in your repository. Anyone who can read the repository can read them.

Store them in GitHub instead. Go to your repository's `Settings > Secrets and variables > Actions` and click `New repository secret`. You can also use the GitHub CLI: `gh secret set API_TOKEN`. Then read the secret in a step:

```yaml
      - name: Deploy
        run: ./deploy.sh
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
```

GitHub hides secret values in the logs. Workflows that run for pull requests from forks do not get your secrets, so people outside your project cannot read them.

## Cost

GitHub Actions is free on standard GitHub-hosted runners in public repositories. Private repositories get a number of free minutes each month, depending on your plan. See [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) for the details.

You now have a workflow that checks every change before it reaches `main`. To learn more, start with the [GitHub Actions quickstart](https://docs.github.com/en/actions/get-started/quickstart).
