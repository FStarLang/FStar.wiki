You can edit F\* code using your favourite text editor, but Emacs,
Atom, and Vim have extensions that add special support for F\*,
including syntax highlighting and interactive development.

#### Emacs

[fstar-mode] implements support for F* programming, including
  
  * Syntax highlighting
  * Unicode rendering (with prettify-symbols-mode)
  * Indentation
  * Real-time verification (requires the Flycheck package)
  * Interactive proofs (à la Proof-General)

fstar-mode requires Emacs 24.3 or newer, and is distributed through
[MELPA]. Add the following to your Emacs init file (usually `.emacs`),
if it is not already there:

```elisp
(require 'package)
(add-to-list 'package-archives '("melpa" . "http://melpa.org/packages/") t)
(package-initialize)
```

Restart Emacs, and run <kbd>M-x package-refresh-contents</kbd>, then
<kbd>M-x package-install RET fstar-mode RET</kbd>. Future updates can
be downloaded using <kbd>M-x list-packages</kbd>.

If `fstar.exe` is not already in your path, set the `fstar-executable`
variable:

```elisp
(setq-default fstar-executable "path-to-fstar.exe")
```

[fstar-mode]: https://github.com/FStarLang/fstar-mode.el
[MELPA]: http://melpa.org

More documentation here:
https://github.com/FStarLang/fstar-mode.el/blob/master/README.md


#### Vim

[VimFStar] is a [Vim] plugin for F* that also supports interactive
development and syntax highlighting.

[Vim]: http://www.vim.org/
[VimFStar]: https://github.com/FStarLang/VimFStar

#### Atom (discontinued?)

The [Atom] package for F* supports
syntax highlighting via [atom-fstar] and (Proof General style)
interactive development via [fstar-interactive].

[Atom]: https://atom.io/
[atom-fstar]: https://github.com/FStarLang/atom-fstar
[fstar-interactive]: https://github.com/FStarLang/fstar-interactive