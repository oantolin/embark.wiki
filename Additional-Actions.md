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

## Very large files and sudo edit 

Don't forget you have to install them as well as `quelpa-use-package` to use `:quelpa` keyword for package installation

```el
(use-package embark
  :after (sudo-edit vlf)
  :bind
  (:map
   minibuffer-local-completion-map
   ("M-o" . embark-act)
   :map embark-file-map
   ("s" . sudo-edit)
   ("l" . vlf))
  :quelpa
  (embark :repo "oantolin/embark" :fetcher github))
```
