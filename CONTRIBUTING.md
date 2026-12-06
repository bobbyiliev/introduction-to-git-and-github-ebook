# Contributing

## Pull Requests

### Creating a Pull Request

To suggest a change, open a pull request. The Pull Requests chapter of this book explains how, and so does
[this tutorial](https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github).

Write in plain English that readers who are new to Git and to English can follow: short sentences, common words,
and commands that you have tested with a current version of Git.

### File Location/Types

### [`ebook`](./ebook)

This directory holds all of the translations of the eBook.

### [`ebook/{LANG}`](./ebook/{LANG})

In the `ebook` directory we have the translations of the eBook in different languages.

If you are adding a new translation, make sure to make a copy of the `./ebook/en` directory and use the language code as the new directory name.

### [`ebook/{LANG}/content`](./ebook/{LANG}/content)

All the Markdown files for the 'Introduction to Git and GitHub' guide are located within the `content` directory for the specific language.

For example if you are adding a Bulgarian translation copy the `./ebook/en` folder to `./ebook/bg`, translate the `.md` files in the `content` directory and submit a PR.

### PDF Generation

The project uses [Ibis Next](https://github.com/Hi-Folks/ibis-next), maintained by [Roberto Butti](https://github.com/roberto-butti) and originally developed by [Mohamed Said](https://github.com/themsaid).

To build the PDF and EPUB files on your computer, follow the steps in the [Build the eBook](README.md#build-the-ebook) section of the README.

## Issue Creation

In the event that you have an issue using the guide or have a suggestion for a change but don't want to contribute changes,
we are more than happy to help.
Make sure that when you create your issue, it follows the format for the type of issue you select
(it has individual templates for each issue type).

Issue template types include the following:

- Bug Reporting
- Feature Requests
- Help Requests
