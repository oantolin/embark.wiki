This page lists examples of additional actions that might be useful to use with embark.

## Magit status of repo containing a given file

You can bind this action in `embark-file-map` to run `magit-status` on the git repo containing the target file:

```elisp
(defun embark-magit-status ()
  "Run `magit-status` on repo containing the embark target."
  (interactive)
  (magit-status (locate-dominating-file (embark-target) ".git")))
```