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

(add-to-list 'marginalia-prompt-categories '("recipe\\|package" . straight))
```

## Password-store actions using [password-store.el](https://git.zx2c4.com/password-store/tree/contrib/emacs/password-store.el)

```elisp
  (embark-define-keymap embark-password-store-actions
    "Keymap for actions for password-store."
    ("c" password-store-copy)
    ("f" password-store-copy-field)
    ("i" password-store-insert)
    ("I" password-store-generate)
    ("r" password-store-rename)
    ("e" password-store-edit)
    ("k" password-store-remove)
    ("U" password-store-url))

  (add-to-list 'embark-keymap-alist '(password-store . embark-password-store-actions))

  ;; Either add a prompt classifier or overwrite password-store--completing-read
  (add-to-list 'marginalia-prompt-categories '("Password entry" . password-store))
```

Instead of adding the `marginalia-prompt-categories` classifier, it is also possible to overwrite the `completing-read` function of `password-store.el` directly.

```elisp
(defun password-store--completing-read ()
  "Read a password entry in the minibuffer, with completion."
  (completing-read
   "Password entry: "
   (let ((passwords (password-store-list)))
     (lambda (string pred action)
       (if (eq action 'metadata)
           '(metadata (category . password-store))
         (complete-with-action action passwords string pred))))))
```

## Actions for textual representations of keyboard macros

The [GNU Hyperbole](https://www.gnu.org/software/hyperbole/) package is full of interesting ideas, one of which is to provide a convenient way to execute readable written representations of keyboard macros found in text buffers. Hyperbole's notation surrounds these in braces, so, for example `{M-< hello! C-M-f}` will go to the beginning of the buffer, insert the string "hello!" and then move forward one s-expression. We can teach Embark to recognize this notation and to offer several actions for one of these textual keyboard macros:

1. Run it!, by far the most useful action.
2. Save it on the keyboard macro ring, which means it becomes the current keyboard macro and can be executed with `C-x e` or `<f4>` in the default bindings.
3. Name it, which prompts for a symbol and create a new command you can run with `M-x`.
4. Bind it, which prompts for a key sequence and binds it to the keyboard macro (this has some convenient special treatment for keybindings of the form `C-x C-k [0-9A-Z]` , see `kmacro-bind-to-key` for details).

Here's the code:

```elisp
(defun target-kmacro ()
  "Target a textual kmacro in braces."
  (save-excursion
    (let ((beg (progn (skip-chars-backward "^{}\n") (point)))
          (end (progn (skip-chars-forward "^{}\n") (point))))
      (when (and (eq (char-before beg) ?{)
                 (eq (char-after end) ?}))
        (cons 'kmacro (buffer-substring-no-properties beg end))))))

(add-to-list 'embark-target-finders 'target-kmacro)

(defun run-kmacro (arg kmacro)
  (interactive "p\nsKmacro: ")
  (kmacro-call-macro arg t nil (kbd kmacro)))

(defun save-kmacro (kmacro)
  (interactive "sKmacro: ")
  (kmacro-push-ring)
  (setq last-kbd-macro (kbd kmacro)))

(defun name-kmacro (kmacro name)
  (interactive "sKmacro: \nSName: ")
  (let ((last-kbd-macro (kbd kmacro)))
    (kmacro-name-last-macro name)))

(defun bind-kmacro (kmacro)
  (interactive "sKmacro: \n")
  (let ((last-kbd-macro (kbd kmacro)))
    (kmacro-bind-to-key nil)))

(embark-define-keymap kmacro-map
  "Actions on kmacros."
  ("RET" run-kmacro)
  ("s" save-kmacro)
  ("n" name-kmacro)
  ("b" bind-kmacro))

(add-to-list 'embark-keymap-alist '(kmacro . kmacro-map))
```