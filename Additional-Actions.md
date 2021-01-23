This page lists examples of additional actions that might be useful. Bind actions in the maps of `embark-keymap-alist` to make use of them within embark.

## File actions

You can bind these in `embark-file-map`.

### Magit status of repo containing a given file

```elisp
(defun embark-magit-status (file)
  "Run `magit-status` on repo containing the embark target."
  (interactive "GFile: ")
  (magit-status (locate-dominating-file file ".git")))
```

## Very large files and sudo edit 

Don't forget you have to install them as well as `quelpa-use-package` to use `:quelpa` keyword for package installation

```elisp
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

## Package actions using straight.el

```elisp
(embark-define-keymap embark-straight-map
  ("u" straight-visit-package-website)
  ("r" straight-get-recipe)
  ("i" straight-use-package)
  ("c" straight-check-package)
  ("F" straight-pull-package)
  ("f" straight-fetch-package)
  ("p" straight-push-package)
  ("n" straight-normalize-package)
  ("m" straight-merge-package))

(add-to-list 'embark-keymap-alist '(straight . embark-straight-map))

(add-to-list 'marginalia-prompt-categories '(("recipe\\|package" . straight)))
```