This page lists examples of additional actions that might be useful. Bind actions in one of the maps in `embark-keymap-alist` to make use of as actions within embark.

## Magit status of repo containing a given file

You can bind this action in `embark-file-map` to run `magit-status` on the git repo containing the target file:

```elisp
(defun embark-magit-status ()
  "Run `magit-status` on repo containing the embark target."
  (interactive)
  (magit-status (locate-dominating-file (embark-target) ".git")))
```