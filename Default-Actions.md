Remember that you can use any Emacs command as an Embark action, but for convenience some commands are given easy, usually single-letter, keybindings in the Embark keymaps. This page lists the keybindings for actions that come with `embark` by default. In a few cases the action is not simply a built-in Emacs command, so we list a one-sentence description instead.

## General
- `i`: insert target in previously selected buffer
- `w`: save target in kill-ring
- `C-g`: cancel action
- `C-h`: pop up help buffer with available keybindings for actions
- `C-u`, `0` ... `9`: set prefix arguments for action

## File
- `f`: `find-file`
- `o`: `find-file-other-window`
- `d`: `delete-file`
- `D`: `delete-directory`
- `r`: `rename-file`
- `c`: `copy-file`
- `!`: `shell-command`
- `&`: `async-shell-command`
- `=`: `ediff-files`
- `e`: Open eshell in directory of target
- `+`: `make-directory`
- `I`: insert relative path
- `W`: save relative path
- `x`: open file externally in default application registered with OS

## Buffer
- `k`: `kill-buffer`
- `b`: `switch-to-buffer`
- `o`: `switch-to-buffer-other-window`
- `z`:  bury buffer
- `q`: kill buffer and window
- `r`: rename buffer
- `=`: `ediff-buffers`
- `|`: shell command on buffer

## Symbol (commands, functions & variables)
- `h`: describe symbol
- `c`: lookup command in Emacs info manual
- `s`: lookup symbol in Elisp info manual
- `d`: goto definition
- `e`: `eval-expression` (for a variable this immediately shows the value, but for a function it wraps it in parenthesis and leaves point ready to insert arguments)

## Packages
- `h`: `describe-package`
- `i`: `package-install`
- `d`: `package-delete`
- `r`: `package-reinstall`
- `u`: use `browse-url` to open the package homepage