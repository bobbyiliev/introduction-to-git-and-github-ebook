# Introduction to GitHub

Before you learn more Git commands, take a few minutes to get familiar with GitHub.

Git is the tool that tracks the changes in your code on your computer. GitHub is a website that hosts Git repositories. You push your local projects there, and it acts as a central place where you and your team share code, review changes, and track work.

## Create a GitHub account

To create an account, go to [github.com](https://github.com) and click **Sign up**. Enter your email address, a password, and a username. Your username will be part of all your repository URLs, for example `github.com/your_username/demo-repo`, so choose it with care.

GitHub requires two-factor authentication (2FA) for accounts that contribute code. With 2FA, you sign in with your password plus a second step, such as a code from an authenticator app, a passkey, or a security key. GitHub asks you to set it up after you create your account. See the GitHub docs on [two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa) for details.

## Your GitHub profile

After you sign up, your public profile is at `https://github.com/your_username`. You can add a picture, a short bio, and a profile README there. Here is an example: [GitHub Profile](https://github.com/bobbyiliev)

![GitHub Profile](https://imgur.com/rZgIaOy.png)

## Create a new repository

A repository, or *repo* for short, is a project. It holds all the files of your application or website, together with their history.

To create a new repository, click the **+** sign in the top right corner of any GitHub page and choose **New repository**:

![Create new GitHub repository](https://imgur.com/HAANHiz.png)

On the **Create a new repository** page, fill in the following:

* **Owner**: your own account, or an organization you belong to
* **Repository name**: a short, descriptive name, for example `demo-repo`
* **Description** (optional): one sentence about what the project does
* **Visibility**: **Public** or **Private** (see the next section)
* **Add README**: creates a `README.md` file with the project name
* **Add .gitignore**: adds a list of files that Git should ignore, with templates for many languages
* **Add license**: adds a license file, for example MIT, that tells others how they may use your code

For this book, create a repository called `demo-repo` and leave README, .gitignore, and license turned off. You will create these files on your computer and push them, and an empty repository makes the first push simpler.

Click **Create repository**. Because the repository is empty, GitHub shows a **Quick setup** page with the commands to push a local project to it:

![GitHub push local project](https://imgur.com/HXRQvMu.png)

You will go through these steps in the next chapters.

## Public and private repositories

You choose the visibility of each repository:

* A **public** repository can be seen by anyone on the internet. People can read and copy the code, but only you and the people you add can make changes to it directly. Open source projects are public.
* A **private** repository can only be seen by you and the people you invite.

You can change the visibility later in the repository settings.

## Add collaborators to your project

Collaborators are people who can push changes directly to your repository, for example your teammates. To add one, open the repository, go to **Settings > Collaborators**, click **Add people**, and enter their GitHub username or email address. They get an invitation that they need to accept.

## The README.md file

The `README.md` file is the introduction to your repository. GitHub shows it on the main page of the repository, below the list of files. The `.md` extension stands for Markdown, a simple text format for headings, lists, and links.

A good README explains:

* What the project does
* How to install and run it
* How others can contribute

Many people decide in a few seconds whether a project is useful to them, based on its README. A clear README helps people use your project and contribute to it. For more tips, see the GitHub docs [about READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes).

## GitHub stars

You can *star* a repository on GitHub. People star a repository for two main reasons:

* To save it for later. You can find all your starred repositories in your profile.
* To show support to the people who created and maintain the project.

To star a repository, open it on GitHub and click the **Star** button at the top right of the page. For example, open the repository of this book:

[https://github.com/bobbyiliev/introduction-to-git-and-github-ebook](https://github.com/bobbyiliev/introduction-to-git-and-github-ebook)

![GitHub Star button](https://user-images.githubusercontent.com/53145644/136269993-95e3909b-dc9e-4ff0-91b9-470c991cf66f.PNG)

When you find a project useful, a star is a quick way to say thanks to its authors. In the next chapter, you will create your first local Git project.
