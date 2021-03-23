Remember that you can use any Emacs command as an Embark action, but for convenience some commands are given easy, usually single-letter, keybindings in the Embark keymaps. This page lists the keybindings for actions that come with `embark` by default. In a few cases the action is not simply a built-in Emacs command, so we list a one-sentence description instead.

## General
- `i`: insert target in previously selected buffer
- `w`: save target in kill-ring
- `E`: create a buffer of all target candidates in a candidate appropriate mode
- `S`: create an embark collect buffer of all target candidates
- `L`: create an updating embark collect buffer of all target candidates
- `B`: while reading arguments convert one command into another 
- `C-g`: cancel action
- `C-h`: pop up help buffer with available keybindings for actions
- `C-u`, `0` ... `9`: set prefix arguments for action

## File
- `RET`: `find-file`
- `f`: `find-file`
- `o`: `find-file-other-window`
- `d`: `delete-file`
- `D`: `delete-directory`
- `r`: `rename-file`
- `c`: `copy-file`
- `j`: jump to file in a dired buffer
- `!`: `shell-command`
- `&`: `async-shell-command`
- `=`: `ediff-files`
- `e`: Open eshell in directory of target
- `+`: `make-directory`
- `I`: insert relative path
- `W`: save relative path
- `l`: `load-file`
- `b`: `byte-compile-file`
- `R`: `byte-recompile-directory`
- `x`: when using consult, open file externally in default application registered with OS

## Buffer
- `RET`: `switch-to-buffer`
- `k`: `kill-buffer`
- `I`: `insert-buffer`
- `b`: `switch-to-buffer`
- `o`: `switch-to-buffer-other-window`
- `z`:  bury buffer
- `q`: kill buffer and window
- `r`: rename buffer
- `=`: `ediff-buffers`
- `|`: shell command on buffer



## Bookmarks
- `d`: `bookmark-delete`
- `r`: `bookmark-rename`
- `R`: `bookmark-relocate`
- `l`: `bookmark-locate`
- `i`: `bookmark-insert`
- `I`: insert bookmark at point in buffer
- `j`: `bookmark-jump`
- `o`: `bookmark-jump-other-window`
- `f`: `bookmark-jump-other-frame)`

## Symbol (commands, functions & variables)
- `RET`: goto definition
- `h`: `describe-symbol`
- `H`: toggle highlighting of symbol
- `s`: lookup symbol in Elisp info manual
- `d`: goto definition
- `b`: `where-is`
- `e`: `eval-expression` (for a variable this immediately shows the value, but for a function it wraps it in parenthesis and leaves point ready to insert arguments)

## Identifiers (in any programming language)
- `RET`: `xref-find-definitions`
- `h`: `display-local-help`
- `H`: toggle highlighting of symbol
- `d`: `xref-find-definitions`

## Packages
- `h`: `describe-package`
- `i`: `package-install`
- `I`: insert package name at point in buffer
- `d`: `package-delete`
- `r`: `package-reinstall`
- `u`: use `browse-url` to open the package homepage
- `a`: `package-autoremove`
- `g`: `package-refresh-contents`

## Unicode character names
- `I`: insert named unicode character in previously selected buffer (note that `i` would insert the unicode character's *name*, this inserts the *character*)
- `W`: save named unicode character in kill-ring (note that `w` would save the character's *name* in the kill-ring)

## Active region

These actions are offered if there is an active region in the current buffer.

- `u`: `upcase-region`
- `l`: `downcase-region`
- `c`: `capitalize-region`
- `|`: `shell-command-on-region`
- `e`: `eval-region`
- `i`: `indent-rigidly`
- `TAB`: `indent-region`
- `f`: `fill-region-as-paragraph`
- `r`: `rot13-region`
- `=`: `count-words-region`
- `s`: `whitespace-cleanup-region`
- `o`: `org-table-convert-region`
- `;`: `comment-or-uncomment-region`
- `w`: `write-region`
- `m`: `apply-macro-to-region-lines`
- `n`: `narrow-to-region`
- `RET`: examine the contents of the active region and offer the appropriate actions for its type (currently this detects files, symbols and buffer names).
