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

## Use which key like a key menu prompt

```elisp
(setq embark-action-indicator
      (defun embark-which-key-setup ()
        (let ((help-char nil)
              (which-key-show-transient-maps t)
              (which-key-replacement-alist
               (cons '(("^[0-9-]\\|kp-[0-9]\\|kp-subtract\\|C-u$" . nil) . ignore)
                     which-key-replacement-alist)))
          (setq-local which-key-show-prefix nil)
          (setq-local which-key-persistent-popup t)
          (which-key--update)))
      embark-become-indicator embark-action-indicator)

(add-hook 'embark-pre-action-hook
          (defun embark-which-key-tear-down ()
            (kill-local-variable 'which-key-persistent-popup)
            (kill-local-variable 'which-key-show-prefix)
            (unless which-key-persistent-popup
              (which-key--hide-popup-ignore-command))))
```

The value of `which-key-replacement-alist` is to omit the cancel and help commands, as well as all commands that just set the prefix argument for the next command.

## Dedicate the occur buffer to its window and keep it selected after actions

```elisp
(add-hook 'embark-occur-mode-hook
          (defun embark-occur-setup+ ()
            (set-window-dedicated-p (selected-window) 'yes)))

(defvar embark-prev-occur-window+ nil)

(add-hook 'embark-pre-action-hook
          (defun embark-occur-remember+ ()
            (when (derived-mode-p 'embark-occur-mode)
              (setq embark-prev-occur-window+ (selected-window)))))

(add-hook 'embark-post-action-hook
          (defun embark-occur-reselect+ ()
            (when (window-live-p embark-prev-occur-window+)
              (select-window embark-prev-occur-window+)
              (setq embark-prev-occur-window+ nil))))
```

## Refresh candidate list after action

Some actions, such as `delete-file`, `rename-file` or `kill-buffer` can change the candidate list. To get the completion UI to refresh automatically use the following:

### Icomplete

```elisp
(add-hook 'embark-pre-action-hook #'completion--flush-all-sorted-completions)
```

### Selectrum

```elisp
(defun refresh-selectrum ()
  (setq selectrum--previous-input-string nil))

(add-hook 'embark-pre-action-hook #'refresh-selectrum)
```

### Embark Live Occur

```elisp
(add-hook 'embark-post-action-hook #'embark-occur--update-linked)
```

## Automatically resizing the Embark Live Occur buffer to fit the contents

This produces an effect similar to `(setq resize-mini-windows t)` for the minibuffer.

```elisp
(advice-add 'tabulated-list-revert :after
            (defun resize-embark-live-occur-window (&rest _)
              (when (and (eq major-mode 'embark-occur-mode)
                         (string-match-p "Live" (buffer-name)))
                (fit-window-to-buffer (get-buffer-window)
                                      (floor (frame-height) 2) 1))))
```