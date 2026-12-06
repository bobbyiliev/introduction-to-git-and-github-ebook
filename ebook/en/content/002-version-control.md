# Version Control

*Version control*, also called *source control*, is a way to track and manage every change to your code. Before you learn the Git commands, it helps to understand what version control does for you.

## Why use version control

* **Full history**: every change is saved with the author, the date, and a message that explains it.
* **Go back in time**: if something breaks, you can compare versions and return to one that worked.
* **Teamwork**: several people can work on the same project at the same time, each on their own copy, and then merge their work together.
* **Safe experiments**: you can try a new idea on a separate branch without touching the working code.
* **Backup**: a copy of the project lives on a server, so you do not lose your work if your laptop breaks.

## What is a version control system

A version control system (VCS), also called a source code manager (SCM), is a tool that keeps track of changes to a file or a set of files. It lets you look back through the history, compare changes over time, and restore an earlier state of your code.

Git is by far the most popular version control system. You may also hear about older or less common systems such as Subversion (SVN) and Mercurial. Like Git, they are free and open source.

![Version Control](https://user-images.githubusercontent.com/21223421/111696461-03056580-883d-11eb-82c4-7f8d926629e6.png)

## Local and remote repositories

A *repository* (or *repo*) is a project folder together with its full history.

* A **local repository** is the copy on your own computer. You make changes and commits here, even without an internet connection.
* A **remote repository** is a copy on a server, for example on GitHub. You *push* your commits to it, and you *pull* other people's commits from it.

Git is a *distributed* version control system. This means that every developer has a full copy of the repository, with the whole history, on their own machine. Older systems such as SVN are *centralized*: the history lives only on one server, and you need a connection to it for most actions.

Because your code is also stored on a remote repository, your work is safe even if something goes wrong with your laptop. You will learn more about local and remote repositories in the next chapters.
