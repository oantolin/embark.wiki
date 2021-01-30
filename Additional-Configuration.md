This page lists example of additional configuration that might be useful to use with `embark`.

## Use which key like a key menu prompt

```elisp
(setq embark-action-indicator
      (lambda (map _target)
        (which-key--show-keymap "Embark" map nil nil 'no-paging)
        #'which-key--hide-popup-ignore-command)
      embark-become-indicator
      (lambda (map)
        (which-key--show-keymap "Embark" map nil nil 'no-paging)
        #'which-key--hide-popup-ignore-command))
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

### Embark Collect

```elisp
(add-hook 'embark-post-action-hook #'embark-collect--update-linked)
```

## Automatically resizing auto-updating Embark Collect buffers to fit their contents

This produces an effect similar to `(setq resize-mini-windows t)` for the minibuffer.

```elisp
(add-hook 'embark-collect-post-revert-hook
          (defun resize-embark-collect-window (&rest _)
            (when (memq embark-collect--kind '(:live :completions))
              (fit-window-to-buffer (get-buffer-window)
                                    (floor (frame-height) 2) 1))))))
```

## Showing Embark actions keys in keycast-mode

Because of the way embark-act works, @tarsius's excellent [keycast](https://github.com/tarsius/keycast) package never finds out that Embark actions are commands nor what keys you pressed to run them. The following configuration fixes that:

```elisp
(defun store-action-key+cmd (cmd)
  (setq keycast--this-command-keys (this-single-command-keys)
        keycast--this-command cmd))

(advice-add 'embark-keymap-prompter :filter-return #'store-action-key+cmd)

(defun force-keycast-update (&rest _)
  (force-mode-line-update t))

(dolist (cmd '(embark-act embark-act-noexit embark-become))
  (advice-add cmd :before #'force-keycast-update))
```

## Pause Selectrum while using embark-collect-live

```elisp
(defun pause-selectrum ()
  (when (eq embark-collect--kind :live)
    (with-selected-window (active-minibuffer-window)
      (shrink-window selectrum-num-candidates-displayed)
      (setq-local selectrum-num-candidates-displayed 0))))

(add-hook 'embark-collect-mode-hook #'pause-selectrum)
```

## Associate commands with actions

Ivy allows to associate commands with specific actions. The classification hooks embark provides allow you to easily 
define actions which are useful for a wider range of contexts. But you can also define adhoc actions and actions which are specific to their 
command by setting `embark-overriding-keymap`. You can also use this variable to setup your own mappings for commands with custom actions by using something like this: 

```elisp
(defvar my-actions
  (let ((map (make-sparse-keymap)))
    (define-key map "d"
      (defun example-action ()
        (interactive)
        (message "Do something with %s" (embark-target))))
    map))

(defvar my-action-map-alist
  '((example-command . my-actions)))

(add-hook 'minibuffer-setup-hook
          (defun my-setup-actions ()
            (when-let ((map (cdr (assoc this-command my-action-map-alist))))
              (setq-local embark-overriding-keymap (symbol-value map)))))

(defun example-command ()
  (interactive)
  (completing-read "Check: " '("this" "out")))
```