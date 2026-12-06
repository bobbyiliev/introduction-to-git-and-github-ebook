# Basic Shell Commands

In this book you will use Git from the command line. To find your way around the terminal, you need a few basic shell commands. This chapter covers the ones you will use most.

> Note: These commands work on Linux and macOS. On Windows, use **Git Bash**, which comes with Git for Windows. The old Windows Command Prompt (CMD) uses different commands, for example `dir` instead of `ls`.

## The `pwd` command

`pwd` stands for *print working directory*. It shows the full path of the folder you are in right now:

```bash
pwd
```

Output:

```text
/home/alex
```

When you open a new terminal, you usually start in your home directory.

## The `ls` command

The `ls` command lists the files and folders in the current directory:

```bash
ls
```

Output:

```text
Documents
Downloads
```

Files and folders whose names start with a dot, such as `.git`, are hidden. To see them as well, add the `-a` flag:

```bash
ls -a
```

For more information about the `ls` command, see [this tutorial](https://devdojo.com/tnylea/ls-command).

## The `mkdir` command

`mkdir` stands for *make directory*. It creates a new, empty folder. To create a folder called `practice`, run:

```bash
mkdir practice
```

If you run `ls` again, the new folder is in the list:

```text
Documents
Downloads
practice
```

You can create several folders at once by listing their names one after the other, for example `mkdir docs images`.

## The `cd` command

`cd` stands for *change directory*. It moves you into another folder. To go into the `practice` folder, run `cd` followed by the folder name:

```bash
cd practice
```

If you run `pwd` now, you will see the new path:

```text
/home/alex/practice
```

To go one level up, back to the parent folder, use `cd ..`:

```bash
cd ..
```

Running `cd` with no folder name takes you back to your home directory.

## The `touch` command

The `touch` command creates a new, empty file if the file does not exist yet. (If the file already exists, it only updates the file's timestamp.)

```bash
touch notes.txt
```

The command above creates an empty file called `notes.txt` in the current directory.

## The `rm` command

`rm` stands for *remove*. It deletes files. To delete the `notes.txt` file, run:

```bash
rm notes.txt
```

To delete a folder and everything inside it, add the `-r` flag:

```bash
rm -r practice
```

> Warning: `rm` deletes files and folders permanently. They do not go to the trash, and you cannot get them back.

## Summary

* `pwd` shows where you are.
* `ls` lists files, and `ls -a` also shows hidden files.
* `cd folder` moves into a folder, and `cd ..` moves one level up.
* `mkdir` creates folders, and `touch` creates empty files.
* `rm` deletes files, and `rm -r` deletes folders.

Shell commands are case sensitive, so `LS` does not work, only `ls`. With these commands you are ready to set up Git in the next chapter.
