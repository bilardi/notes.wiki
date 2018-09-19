# Welcome to the hello-world wiki!
This is a simple text to fill a paragraph.. Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Another paragraph.. Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Follow Markdown edit mode.
* https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
* https://markdown-here.com/

## Block Elements
### Blockquotes
> Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

### Lists
* one
* two
* three
- A
- B
+ C
+ C++

### Code blocks
To create a block of code, use four space for line before code

    public function welcome() {
        return 'Hello world!';
    }

Or use three backticks (\`\`\`) before and after. If you write this

    ```
    ls -ltr
    ```
you obtain
```
date # return current date
```

And again, if you add the name of language (sh, javascript, markdown, python, ruby, .. [see all](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml)), it highlights the syntax. If you write this

    ```sh
    ls -ltr
    ```
you obtain
```sh
date # return current date
```

To create inline spans of code, simply wrap the code in backticks (\`). Markdown will turn `myFunction` into myFunction.

### Horizontal rules

hyphens

---

asterisks

***

underscores

___

## Span Elements
### Links
To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses. (e.g., [GitHub](https://github.com/)). Relative paths are allowed in inline links.
    \[GitHub\]\(https://github.com/\)

To create a reference link, use two sets of square brackets. [[my internal link|internal-ref]] will link to the internal reference internal-ref.
    \[\[my internal link\|internal-ref\]\]

### Emphasis
*italic* = `*italic*`

**bold** = `**bold**`

***bold and italic*** = `***bold and italic***`

~~strikethrough~~ = `~~strikethrough~~`

### Images
if you want to link to an image at https://github.com/unicorn.png with the alternate text My Unicorn, you would write ![My Unicorn](https://github.com/unicorn.png)
    \!\[My Unicorn\]\(https://github.com/unicorn.png\)

## Miscellaneous
### Automatic Links
It s easily produced by writing <https://github.com/>.
    \<https://github.com/\>

### Escaping
To display special characters, use backslash \

