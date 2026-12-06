# Create your GitHub profile

Your GitHub profile shows people what you work on and what you can do. Many job applications ask for a link to it, so a clear profile with a short introduction and your best projects is worth the time.

<img src="https://i.imgur.com/TkXywOV.png" alt="Example of a GitHub profile with a profile README" width="600"/>

[View the full example profile](https://github.com/elenajp)

## Create your profile repository

GitHub shows a README on your profile page if you have a repository with the same name as your username. For the user `your_username`, that is the repository `your_username/your_username`.

1. Go to [github.com/new](https://github.com/new).
2. Enter your username as the repository name. GitHub shows a message that this is a special repository for your profile.
3. Make the repository **Public**. GitHub only shows the README on your profile if the repository is public.
4. Choose to add a README file, then click **Create repository**.

The new `README.md` file is now on your profile. Edit it on GitHub, or clone the repository and edit it on your computer:

```bash
git clone https://github.com/your_username/your_username.git
```

The README uses Markdown. See the GitHub Markdown Cheatsheet chapter for the syntax. In VS Code, press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> (<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> on macOS) to preview the file before you push it.

## What to put in your README

Keep it short. A visitor should understand who you are in a few seconds. A good profile README has:

- **A header image (optional):** a banner with your name, a photo of something you like, or code you worked on. Add the image file to the repository and link to it. If you want to generate one, [REHeader](https://reheader.khaleelgibran.com/) creates header images for profile READMEs.
- **A short introduction:** your name, where you are from, and what you do or want to do.
- **What you are working on:** current projects, what you are learning, and what people can ask you about.
- **Links:** your website, blog, or social accounts.

Here is a simple example:

```markdown
![Banner showing my name](banner.png)

## Hi, I'm Alex Doe

I'm a back-end developer from Berlin. I like Python, Linux and open source.

- I'm currently working on a weather app that uses two public APIs.
- I'm learning Docker and GitHub Actions.
- Ask me about Git, Python or Linux.
- Fun fact: I write code best before 9 a.m.

[![X](https://img.shields.io/badge/X-your__username-000000?logo=x)](https://x.com/your_username)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-your__username-0A66C2?logo=linkedin)](https://www.linkedin.com/in/your_username)
```

The last two lines show badges from [shields.io](https://shields.io) that link to your accounts. Replace `your_username` with your own handle. In the badge URL, a single `_` becomes a space, so write `__` for an underscore.

## Fill in your profile settings

Your profile also shows details from your account settings. Click your profile picture in the top right corner, then go to **Settings > Public profile**. Here you can:

- Upload a profile picture. A clear photo of yourself works well.
- Add your name, a short bio, your pronouns, company and location.
- Add a website and up to four social accounts. GitHub shows them under your name, so you do not need badges for these.

Click **Update profile** to save your changes.

## Pin your best repositories

As the number of your repositories grows, you can pin up to six repositories or gists to the top of your profile. This helps a visitor, for example an employer, see the work you are most proud of first.

Click your profile picture in the top right corner and select **Your profile**. In the "Popular repositories" or "Pinned" section, click **Customize your pins**:

![customize your pins button](https://user-images.githubusercontent.com/21223421/138660927-daef01dc-ae1c-4abc-8b8a-3769733a549e.png)

The "Edit pinned items" window opens. Select up to six repositories and gists:

![choose repositories](https://user-images.githubusercontent.com/21223421/138660995-73a57380-72c1-4272-8648-6d62adfb1e3d.png)

Click **Save pins** when you are done.

## Get inspired

These lists collect profile READMEs from other developers:

- https://github.com/abhisheknaiidu/awesome-github-profile-readme
- https://github.com/elangosundar/awesome-README-templates

Look at a few, then make your own. Keep it clear and easy to read, and avoid fast animations or flashing images. Ask a friend to look at your profile and tell you what they notice first. For all profile options, see [Personalizing your profile](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/personalizing-your-profile) in the GitHub docs.
