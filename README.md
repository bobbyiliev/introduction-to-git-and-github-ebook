<p align="center"><img src="ebook/en/assets/cover.jpg" height="450" width="auto" alt="Introduction to Git and GitHub cover"></p>

<div align="center">
    <p>
        <a name="stars"><img src="https://img.shields.io/github/stars/bobbyiliev/introduction-to-git-and-github-ebook?style=for-the-badge"></a>
        <a name="forks"><img src="https://img.shields.io/github/forks/bobbyiliev/introduction-to-git-and-github-ebook?logoColor=green&style=for-the-badge"></a>
        <a name="contributions"><img src="https://img.shields.io/github/contributors/bobbyiliev/introduction-to-git-and-github-ebook?logoColor=green&style=for-the-badge"></a>
        <a name="license"><img src="https://img.shields.io/github/license/bobbyiliev/introduction-to-git-and-github-ebook?style=for-the-badge"></a>
    </p>
</div>

# Introduction to Git and GitHub

A free, open-source eBook that teaches you the basics of Git and GitHub. You will learn how to track the changes in your code, put your projects on GitHub, and work with other people through branches and pull requests.

The book is for anyone who is new to Git: developers, system administrators, DevOps engineers and students. Each chapter covers one topic, in the order you will need it, and every command was checked with current versions of Git and the GitHub CLI.

**If the book helps you, please give the repository a star.**

## Download

- **PDF**: [light theme](https://github.com/bobbyiliev/introduction-to-git-and-github-ebook/raw/main/ebook/en/export/introduction-to-git-and-github-light.pdf) or [dark theme](https://github.com/bobbyiliev/introduction-to-git-and-github-ebook/raw/main/ebook/en/export/introduction-to-git-and-github-dark.pdf)
- **EPUB** for e-readers: [introduction-to-git-and-github.epub](https://github.com/bobbyiliev/introduction-to-git-and-github-ebook/raw/main/ebook/en/export/introduction-to-git-and-github.epub)
- **Website**: [git.bobby.sh](https://git.bobby.sh)

Released versions are on the [releases page](https://github.com/bobbyiliev/introduction-to-git-and-github-ebook/releases).

## Chapters

- [About the book](ebook/en/content/000-introduction.md)
- [Introduction to Git](ebook/en/content/001-introduction-to-git.md)
- [Version Control](ebook/en/content/002-version-control.md)
- [Installing Git](ebook/en/content/003-installing-git.md)
- [Basic Shell Commands](ebook/en/content/004-basic-shell-commands.md)
- [Git Configuration](ebook/en/content/005-git-configuration.md)
- [Introduction to GitHub](ebook/en/content/006-introduction-to-GitHub.md)
- [Initializing a Git Project](ebook/en/content/007-initializing-a-project.md)
- [Git Status](ebook/en/content/008-git-status.md)
- [Git Add](ebook/en/content/009-git-add.md)
- [Git Commit](ebook/en/content/010-git-commit.md)
- [Git Diff](ebook/en/content/011-git-diff.md)
- [Git Log](ebook/en/content/012-git-log.md)
- [Gitignore](ebook/en/content/013-gitignore-file.md)
- [Authenticating with GitHub](ebook/en/content/014-ssh-keys.md)
- [Git Push](ebook/en/content/015-git-push.md)
- [Git Pull](ebook/en/content/016-git-pull.md)
- [Git Branches](ebook/en/content/017-git-branching.md)
- [Git Merge](ebook/en/content/018-git-merge.md)
- [Undoing Changes](ebook/en/content/019-undoing-in-git.md)
- [Git Clone](ebook/en/content/020-git-clone.md)
- [Forking in Git](ebook/en/content/021-forking-in-git.md)
- [Git Workflow](ebook/en/content/022-git-workflow.md)
- [Pull Requests](ebook/en/content/023-pull-requests.md)
- [Git and VS Code](ebook/en/content/024-git-and-VS-Code.md)
- [GitHub CLI](ebook/en/content/025-github-cli.md)
- [Git Stash](ebook/en/content/026-git-stash.md)
- [Git Alias](ebook/en/content/027-git-alias.md)
- [Git Rebase](ebook/en/content/028-git-rebase.md)
- [GitHub Markdown Cheatsheet](ebook/en/content/030-github-markdown-cheatsheet.md)
- [GitHub Actions basics](ebook/en/content/031-github-actions.md)
- [Create your GitHub profile](ebook/en/content/997-create-your-github-profile.md)
- [Git Cheat Sheet](ebook/en/content/998-git-commands-cheat-sheet.md)
- [Conclusion](ebook/en/content/999-conclusion.md)

## Translations

Community translations of an earlier (2023) edition of the book:

- [Portuguese (Brazil)](ebook/pt_BR/content)
- [Hindi](ebook/hi/content)

## Sponsors

Thank you to the sponsors who support this book.

- **[DevOps Daily](https://devops-daily.com/)**: hands-on DevOps tutorials, interactive simulators, quizzes and exercises, and a weekly newsletter. A good next step after this book, with topics like Docker, Kubernetes, Terraform and CI/CD.
- **[DigitalOcean](https://m.do.co/c/2a9bba940f39)**: if you need a Linux server to practice on or to host your projects, you can create one on DigitalOcean with this referral link.
- **[DevDojo](https://devdojo.com?ref=bobbyiliev)**: tutorials, courses and a community for web developers.

## Video course

If you prefer videos, there is a short [Introduction to Git and GitHub video crash course](https://www.youtube.com/watch?v=UpdhourKi3c&list=PLY7SzAmnEqp7P6KHmBKBVNIjZkXMKh_fn) based on this eBook.

## Build the eBook

The eBook is built with [Ibis Next](https://github.com/Hi-Folks/ibis-next). You need PHP 8.2 or newer and Composer.

```bash
composer global require hi-folks/ibis-next
cd ebook/en
ibis-next pdf          # PDF, light theme
ibis-next pdf dark     # PDF, dark theme
ibis-next epub         # EPUB
```

The files are saved in `ebook/en/export/`. To build a translation, run the same commands in its folder, for example `ebook/pt_BR`.

Every merge to `main` rebuilds the files. A new release is created by running the "Build eBooks" workflow from the Actions tab.

## About the author

My name is Bobby Iliev, and I have been working as a Linux DevOps Engineer since 2014. I am a Linux lover and a supporter of open source, and I believe in sharing knowledge.

Visit my blog at [bobbyiliev.com](https://bobbyiliev.com), follow me on X [@bobbyiliev\_](https://x.com/bobbyiliev_), or [buy me a coffee](https://www.buymeacoffee.com/bobbyiliev).

## Other eBooks

- [101 Linux Commands](https://github.com/bobbyiliev/101-linux-commands)
- [Introduction to Bash Scripting](https://github.com/bobbyiliev/introduction-to-bash-scripting)
- [Introduction to SQL](https://github.com/bobbyiliev/introduction-to-sql)
- [Introduction to Docker](https://github.com/bobbyiliev/introduction-to-docker-ebook)
- [Introduction to Kubernetes](https://github.com/bobbyiliev/introduction-to-kubernetes-ebook)
- [Introduction to Laravel Go](https://github.com/bobbyiliev/introduction-to-laravel-go-ebook)
- [Introduction to Terraform](https://leanpub.com/introduction-to-terraform)
- [Introduction to Linux](https://leanpub.com/introduction-to-linux)

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open a pull request.

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=bobbyiliev/introduction-to-git-and-github-ebook&type=date&legend=top-left)](https://www.star-history.com/#bobbyiliev/introduction-to-git-and-github-ebook&type=date&legend=top-left)

## License

[MIT](LICENSE)
