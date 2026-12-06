# Authenticating with GitHub

Before you can push your local commits to GitHub, Git has to prove to GitHub that you are allowed to write to the repository. You set this up once per computer.

GitHub does not accept your account password for Git commands. Since 2021 you need one of the methods in this chapter instead. GitHub also asks accounts that contribute code to turn on two-factor authentication (2FA), so keep your authenticator app or security key at hand.

## HTTPS or SSH

Git can talk to GitHub over two protocols, HTTPS or SSH. The repository URL is different for each one:

* HTTPS: `https://github.com/your_username/demo-repo.git`
* SSH: `git@github.com:your_username/demo-repo.git`

With SSH, `https://` is replaced by `git@`, and there is a `:` after `github.com` instead of a `/`. The URL you use decides which login method Git uses. On the repository page, you can switch between the two URLs:

![Git And GitHub Login](https://imgur.com/y544tCR.png)

Both work well. If you are not sure which one to choose, start with HTTPS and the GitHub CLI.

## Option 1: HTTPS

### With the GitHub CLI (recommended for beginners)

The [GitHub CLI](https://cli.github.com/) (`gh`) can log you in and set up Git for you. After you install it, run:

```bash
gh auth login
```

Answer the questions, then sign in to GitHub in your browser and enter the one-time code:

```text
? Where do you use GitHub? GitHub.com
? What is your preferred protocol for Git operations on this host? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: 4F2A-9C1B
Press Enter to open https://github.com/login/device in your browser...
✓ Authentication complete.
- gh config git_protocol https
✓ Configured git protocol
✓ Logged in as your_username
```

From now on, `git push` and `git pull` over HTTPS work without asking for a password. The GitHub CLI is covered in more detail in a later chapter.

### With Git Credential Manager

If you installed Git for Windows, you already have [Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager). The first time you push to GitHub, it opens a browser window where you sign in. It then stores your login in the Windows credential store, so you do not have to sign in again. It is also available for macOS and Linux.

### With a personal access token

A personal access token is a long random password that you create on GitHub. This is the manual way, and it is useful on servers without a browser. Go to **Settings > Developer settings > Personal access tokens**, create a fine-grained token that has access to your repository, and copy it. When Git asks for your password, paste the token. See the GitHub docs on [personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for details.

## Option 2: SSH

With SSH, you create a pair of keys on your computer and upload the public key to GitHub.

### Generate an SSH key

Run the following command with your GitHub email address:

```bash
ssh-keygen -t ed25519 -C "alex@example.com"
```

Press Enter to accept the default file location. Then enter a passphrase, which is a password that protects your private key:

```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/alex/.ssh/id_ed25519):
Enter passphrase for "/home/alex/.ssh/id_ed25519" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/alex/.ssh/id_ed25519
Your public key has been saved in /home/alex/.ssh/id_ed25519.pub
```

This creates two files in the `~/.ssh` folder:

* `id_ed25519` is your **private** key. Keep it on your computer and never share it with anyone.
* `id_ed25519.pub` is your **public** key. This is the one you upload to GitHub.

Next, add the private key to the SSH agent, so you do not have to type the passphrase each time:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

```text
Agent pid 4821
Identity added: /home/alex/.ssh/id_ed25519 (alex@example.com)
```

### Add the public key to GitHub

Print your public key and copy the whole line:

```bash
cat ~/.ssh/id_ed25519.pub
```

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJWilROoSk5Ge5OnlDBkZXS/pQOzcUovpX09Za4cdPwk alex@example.com
```

On GitHub, click your profile picture and go to **Settings > SSH and GPG keys > New SSH key**. Give the key a descriptive title, for example `Work laptop`, paste the key into the **Key** field, and click **Add SSH key**.

If you already use the GitHub CLI, `gh ssh-key add ~/.ssh/id_ed25519.pub --title "Work laptop"` does the same.

### Test the connection

```bash
ssh -T git@github.com
```

The first time, SSH asks you to confirm GitHub's fingerprint. Check that it matches `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`, which GitHub publishes in its docs, and type `yes`. You should then see:

```text
Hi your_username! You've successfully authenticated, but GitHub does not provide shell access.
```

Remember to use the SSH URL (`git@github.com:...`) for your repositories. For more details, see the GitHub docs on [connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) or this [SSH keys tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-2).

With authentication set up, you are ready to push your commits to GitHub in the next chapter.
