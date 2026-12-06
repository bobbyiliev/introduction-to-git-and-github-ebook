# Installing Git

To use Git on your computer, you first need to install it. Follow the steps for your operating system below.

## Install Git on Linux

Many Linux distributions come with Git already installed. If yours does not, install it with your package manager:

* On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install git
```

* On Fedora, RHEL, and similar distributions:

```bash
sudo dnf install git
```

## Install Git on macOS

There are two main ways to install Git on a Mac:

* **Xcode Command Line Tools**: open the Terminal app and run `git --version`. If Git is not installed yet, macOS offers to install the Xcode Command Line Tools, which include Git. Click **Install** and wait for it to finish.

* **Homebrew**: if you use [Homebrew](https://brew.sh/), run the following command. Homebrew usually has a newer version of Git than the one from Apple.

```bash
brew install git
```

## Install Git on Windows

Download **Git for Windows** from the official website:

[Install Git on Windows](https://git-scm.com/downloads/win)

The installer includes:

* **Git Bash**, a terminal where you can run Git and the shell commands from this book
* **Git Credential Manager**, which stores your GitHub login so you do not have to type it every time

The default options in the installer are fine for most people.

You can also install Git from the command line with `winget`, the package manager that comes with Windows:

```bash
winget install --id Git.Git -e
```

## Check your Git version

After the installation, open a new terminal (Git Bash on Windows) and check which version of Git you have:

```bash
git --version
```

Example output:

```text
git version 2.56.1
```

Your version number may be different. Any version from 2.40 or newer works for everything in this book.

Now that Git is installed, the next chapter covers a few basic shell commands that you will use together with Git.
