This page lists examples of additional actions that might be useful. Bind actions in the maps of `embark-keymap-alist` to make use of them within embark.

## File actions

You can bind these in `embark-file-map`.

### Magit status of repo containing a given file

```elisp
(defun embark-magit-status ()
  "Run `magit-status` on repo containing the embark target."
  (interactive)
  (magit-status (locate-dominating-file (embark-target) ".git")))
```