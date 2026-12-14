# Code Linters

[TOC]



## Res
### Related Topics
↗ [Code Formatters/ 📲 Formatters Integration](Code%20Formatters.md#📲%20Formatters%20Integration)
↗ [LSP (Language Service Protocol)](../🌋%20Advanced%20Language%20Services/❤️‍🔥%20LSP%20%28Language%20Service%20Protocol%29/LSP%20%28Language%20Service%20Protocol%29.md)
↗ [Programming Style & Coding Conventions](../../Programming%20Style%20&%20Coding%20Conventions.md)


### Learning Resources



## 📲 Linter Integration
Linters has mostly well integrated into LSP implementations for editors' uses. Refer to ↗ [LSP (Language Service Protocol)](../🌋%20Advanced%20Language%20Services/❤️‍🔥%20LSP%20%28Language%20Service%20Protocol%29/LSP%20%28Language%20Service%20Protocol%29.md) and LSP's editor integration section for details.



## Python
### 👉 pyflakes
- [pyflakes](https://pypi.org/project/pyflakes)
- 


### 👉 mypy
[mypy](http://mypy-lang.org/) 


### 👉 pylint
- [`pylint`](https://github.com/PyCQA/pylint)


### 👉 pyright
[![Pyright](https://github.com/microsoft/pyright/raw/main/docs/img/PyrightLarge.png)](https://github.com/microsoft/pyright/blob/main/docs/img/PyrightLarge.png)

🏠 https://github.com/microsoft/pyright

Pyright is a full-featured, standards-based static type checker for Python. It is designed for high performance and can be used with large Python source bases.

Pyright includes both a [command-line tool](https://microsoft.github.io/pyright/#/command-line) and an [extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-pyright.pyright).


📂 Refer to [the documentation](https://microsoft.github.io/pyright) for installation, configuration, and usage details.


### 👉 pycodestyle (formally pep8)
🏠 https://pypi.org/project/pep8/ (pep8)
🏠 https://github.com/PyCQA/pycodestyle (pycodestyle)


pycodestyle is a tool to check your Python code against some of the style conventions in [PEP 8](http://www.python.org/dev/peps/pep-0008/).

> ❗ Note
> This package used to be called `pep8` but was renamed to `pycodestyle` to reduce confusion. Further discussion can be found [in the issue where Guido requested this change](https://github.com/PyCQA/pycodestyle/issues/466), or in the lightning talk at PyCon 2016 by @IanLee1521: [slides](https://speakerdeck.com/ianlee1521/pep8-vs-pep-8) [video](https://youtu.be/PulzIT8KYLk?t=36m).


### 👉 bandit
- [`bandit`](https://pypi.org/project/bandit/)


### 👉 black
- [`black`](https://github.com/psf/black)



## Shell
### 👉 shellcheck
- [shellcheck](https://www.shellcheck.net/) 

Vim
- [`ale`](https://vimawesome.com/plugin/ale) 
- [`syntastic`](https://vimawesome.com/plugin/syntastic) will let you do that. 



## Go
### 👉 gofmt
- gofmt



## Rust
### 👉 rustfmt
- rustfmt



## JS/HTML/CSS
### 👉 prettier
🏠 https://prettier.io/
↗ [Code Formatters/👉 Prettier](Code%20Formatters.md#👉%20Prettier)


### 👉 ESLint


### 👉 Husky



## Ref
[How to Set Up Linter & Formatter for Node.js]: https://javascript.plainenglish.io/how-to-set-up-linter-formatter-for-node-js-d6b34c0c8be5
1. ESLint
2. Prettier
3. Husky

