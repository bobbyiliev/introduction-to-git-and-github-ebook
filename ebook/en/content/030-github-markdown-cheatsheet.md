# GitHub Markdown Cheatsheet

Markdown is the plain text format GitHub uses for `README.md` files, issues, pull requests and comments. GitHub supports GitHub Flavored Markdown (GFM), which adds tables, task lists and a few other features to standard Markdown. This chapter shows the syntax you will use most.

## Headings

Start a line with one to six `#` characters, followed by a space:

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
```

GitHub creates a link anchor for every heading, so you can link to it from the same page (see Links below).

## Emphasis

```markdown
*Italic text* or _Italic text_
**Bold text** or __Bold text__
***Bold and italic text***
~~Strikethrough text~~
```

## Lists

Unordered lists use `-` or `*`. Indent by two or four spaces to nest a list:

```markdown
- First item
- Second item
  - Nested item
```

Ordered lists use numbers:

```markdown
1. First step
2. Second step
   1. Nested step
```

## Task lists

Task lists show checkboxes. In issues and pull requests you can tick them on the page.

```markdown
- [x] Create the repository
- [ ] Add a README.md file
- [ ] Open a pull request
```

## Links

```markdown
[Git documentation](https://git-scm.com/doc)
<https://github.com>
[Jump to the Headings section](#headings)
[Contributing guide](docs/CONTRIBUTING.md)
```

The last example is a relative link to another file in the same repository. In issues and comments, `@your_username` mentions a person and `#123` links to issue or pull request number 123.

## Images

```markdown
![Alt text that describes the image](https://example.com/screenshot.png)
![Project logo](images/logo.png)
```

The alt text is shown when the image cannot load and is read by screen readers, so describe what the image shows.

## Code

Wrap inline code in single backticks: `` `git status` ``.

For a code block, put three backticks on the line before and after the code. Add the language name after the first backticks to get syntax highlighting:

~~~markdown
```bash
git switch -c newFeature
git add feature1.html
git commit -m "Add feature1.html"
```
~~~

Common language names are `bash`, `python`, `javascript`, `json`, `html`, `yaml` and `diff`.

## Tables

Separate columns with `|` and put a line of `-` under the header row. Colons set the alignment of a column:

```markdown
| Command        | What it does         | Used often |
| :------------- | :------------------: | ---------: |
| `git status`   | Shows changed files  |        Yes |
| `git log`      | Shows commit history |        Yes |
```

`:---` aligns left, `:---:` centers and `---:` aligns right. To show a `|` inside a cell, escape it as `\|`.

## Quotes and horizontal lines

```markdown
> This is a quote.
>
> > This is a nested quote.

---
```

Three dashes on their own line (with an empty line above) draw a horizontal line.

## Alerts

Alerts are quotes that GitHub shows with a color and an icon. They are useful in documentation to point out important information. There are five types:

```markdown
> [!NOTE]
> Information the reader should notice, even when skimming.

> [!TIP]
> Advice that helps the reader do something better.

> [!IMPORTANT]
> Information the reader needs to reach their goal.

> [!WARNING]
> Something that needs attention right away to avoid problems.

> [!CAUTION]
> The possible bad results of an action.
```

Use them only where they add value. A page full of alerts is hard to read.

## Footnotes

Add a footnote reference with `[^1]` and write the note anywhere in the file. GitHub shows the notes at the bottom of the page:

```markdown
Git was created in 2005.[^1]

[^1]: It was written by Linus Torvalds for Linux kernel development.
```

## Mermaid diagrams

GitHub draws diagrams from text in a code block with the language `mermaid`. This example draws a small Git history with a feature branch:

~~~markdown
```mermaid
gitGraph
    commit
    branch newFeature
    commit
    checkout main
    commit
    merge newFeature
```
~~~

Mermaid also supports flowcharts, sequence diagrams and more. See the [Mermaid documentation](https://mermaid.js.org) for the full syntax.

## Collapsed sections

Use the HTML `<details>` and `<summary>` tags to hide long content until the reader clicks the title:

```html
<details>
<summary>Full error log</summary>

Paste the long log here. Markdown works inside if you leave an empty line after the summary.

</details>
```

## Keyboard keys

The `<kbd>` tag shows text as a keyboard key:

```html
Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.
```

## Learn more

GitHub keeps the full syntax in its [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) guide. To see how a file will look before you commit it, use the Preview tab when you edit a file on GitHub, or press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> (<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> on macOS) in VS Code. In the next chapter, you will use this syntax to build your GitHub profile README.
