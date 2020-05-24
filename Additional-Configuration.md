This page lists example of additional configuration that might be useful to use with `embark`.

## Exiting the minibuffer without prefix keys

For some actions you might find you almost always want to exit the minibuffer afterwards. For example @protesilaos likes exiting the minibuffer after inserting the target into the previously selected buffer and [wrote this configuration](https://protesilaos.com/dotemacs/#h:e97988bc-fd77-4dca-b74a-0897087624bd) to achieve it:

```elisp
(use-package embark
  :load-path "~/.emacs.d/prot-dev/embark/"
  :config
  (defun prot/embark-insert-exit ()
    "Like `embark-insert' but exits current recursive minibuffer."
    (interactive)
    (with-minibuffer-selected-window (insert (embark-target)))
    (abort-recursive-edit))

  (defun prot/embark-insert-exit-all ()
    "Like `embark-insert' but exits all recursive minibuffers."
    (interactive)
    (with-minibuffer-selected-window (insert (embark-target)))
    (top-level))

  :bind (:map minibuffer-local-completion-map
              ("M-o" . embark-act)
              :map embark-general-map
              ("m" . prot/embark-insert-exit)
              ("j" . prot/embark-insert-exit-all)
              ("h" . embark-describe-symbol)))
```

Notice how he also makes `embark-describe-symbol` always accesible by binding it in the general map.


## Bind commands from external packages 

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

## Magit status of repo containing a given file

You can bind this action in `embark-file-map` to run `magit-status` on the git repo containing the target file:

```elisp
(defun embark-magit-status ()
  "Run `magit-status` on repo containing the embark target."
  (interactive)
  (magit-status (locate-dominating-file (embark-target) ".git")))
```

## Use which key like a key menu prompt

```elisp
(defun embark-wk@show-help (&rest _)
  (when (memq this-command '(embark-act embark-exit-and-act))
    (let ((which-key-show-transient-maps t))
      (which-key--update))))

(dolist (fun '(universal-argument
               digit-argument
               negative-argument
               embark--bind-actions))
  (advice-add fun :after #'embark-wk@show-help))

(advice-add #'which-key--echo :before-until
               (defun which-key@minibufferp (&rest _)
                 (minibufferp)))
```