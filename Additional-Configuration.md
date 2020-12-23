This page lists example of additional configuration that might be useful to use with `embark`.

## Use which key like a key menu prompt

```elisp
(setq embark-action-indicator
      (lambda (map) (which-key--show-keymap "Embark" map nil nil 'no-paging)
        #'which-key--hide-popup-ignore-command)
      embark-become-indicator embark-action-indicator))
```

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