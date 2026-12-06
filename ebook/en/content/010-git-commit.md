# Git Commit

A commit is a saved snapshot of your staged changes, with a message that explains the change. Once your files are staged with `git add`, the next step is to commit them.

## Making your first commit

Run `git status` to check what is staged:

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
```

Only the `README.md` file is staged, so it is the only file in the commit. Commit it with:

```bash
git commit -m "Add README.md"
```

```text
[main (root-commit) 64f821a] Add README.md
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

Rundown of the command:

* `git commit`: saves the changes that you staged with `git add`.
* `-m`: the commit message follows directly after this option.
* `"Add README.md"`: the commit message, in quotes.

If you leave out `-m`, Git opens the text editor that you set in the Git configuration chapter, and you type the message there. Save and close the editor to finish the commit.

Run `git status` again:

```bash
git status
```

```text
On branch main
nothing to commit, working tree clean
```

Git has nothing to commit, because all your changes are now saved in the commit.

## Writing good commit messages

You and your team will read commit messages for years. A good message makes it easy to understand the history of a project. Follow these rules:

* Keep the first line, the subject line, short: about 50 characters, and not more than 72.
* Write the subject in the imperative mood, as if you give a command: "Add login page", not "Added login page" or "Adds login page".
* Do not end the subject line with a period.
* If the change needs more explanation, leave an empty line after the subject and then explain why you made the change. The code already shows what changed.

For a longer message, run `git commit` without `-m` and write it in your editor:

```text
Fix crash when the user has no profile picture

The profile page expected every user to have a picture and crashed
for new accounts. Show a default image instead.
```

## Committing changed files

Make another change to the `README.md` file. You can edit the file in your text editor, or run:

```bash
echo "Git helps you track changes." >> README.md
```

This adds a new line at the end of the file. Check the status:

```bash
git status
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
```

Git sees that `README.md` was modified. You can stage it with `git add` and then commit, or do both in one step with the `-a` option:

```bash
git commit -a -m "Describe the project in README.md"
```

The `-a` option stages all changes to files that Git already tracks, then commits them. It does not add new, untracked files. For those, you still need `git add`.

## Changing the last commit

If you made a typo in the last commit message, or forgot to include a change, you can fix the last commit with `--amend`. Stage the missing change first, if there is one, then run:

```bash
git commit --amend -m "Describe the project in README.md"
```

This replaces the last commit with a new one that includes your staged changes and the new message. If you leave out `-m`, Git opens your editor with the old message so that you can change it.

> Warning: Only amend commits that you have not pushed yet. Amending a pushed commit rewrites history that other people may already have, and your next push will be rejected.

## Signing commits

You can sign your commits to prove that they come from you. GitHub shows a "Verified" label next to signed commits when it knows your signing key. Signing with an SSH key needs the least setup, because you can use the same key that you use to connect to GitHub. You will learn how to create an SSH key in the "Authenticating with GitHub" chapter.

### Signing with an SSH key

Tell Git to use SSH for signing, which key to use, and to sign every commit:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

From now on, Git signs each commit that you make. To sign a single commit only, leave out the `commit.gpgsign` setting and use the `-S` option:

```bash
git commit -S -m "Add README.md"
```

For GitHub to show your commits as verified, add the same public key to your account as a signing key:

1. On GitHub, go to **Settings > SSH and GPG keys > New SSH key**.
2. Set **Key type** to **Signing Key**.
3. Paste the content of your `~/.ssh/id_ed25519.pub` file and save the key.

You can use the same key for authentication and for signing, but you need to add it to GitHub twice, once for each key type.

### Signing with a GPG key

GPG is the older way to sign commits and works too. You create a GPG key with `gpg --full-generate-key`, add the public key on GitHub under **Settings > SSH and GPG keys > New GPG key**, and tell Git the key ID:

```bash
git config --global user.signingkey YOUR_GPG_KEY_ID
git config --global commit.gpgsign true
```

See the GitHub documentation on [commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification) for the full steps.

The `git status` command shows which files changed, but not what the changes are. In the next chapter, you will learn how to see the exact changes with `git diff`.
