Individual variation is allowed, but there are rules, too.

## Indentation

No tab characters in source code, _**ever**_.

In both Scala and Java, indent two spaces at a time.

## Braces

In Scala, keeping opening curly braces on the same line is required. Anything else plays havoc with semicolon inference. So in Java, we do the same.

It's up to you whether a closing curly brace gets a line all to itself or not.

## Width

Some old files are wrapped around 80.  As the world has moved forward, though, monitors have gone all widescreen, and there's plenty more room for expression on a single line.  Try to keep lines under 120 characters in length.

## Editor config

### Emacs

For your `.emacs.el`:
```elisp
(defun my-java-mode-hook ()
  (setq tab-width 2)
  (setq indent-tabs-mode nil)
  (local-set-key (kbd "RET") 'newline-and-indent)
  (font-lock-mode 1)
  (c-add-style
   "netlogo-java"
   '((c-basic-offset . 2)
     (c-comment-only-line-offset . 0)
     (c-hanging-comment-starter-p . nil) ; for javadoc?
     (c-offsets-alist . ((substatement-open . 0)
			 (inline-open . 0)
			 (inline-close . 0)
			 (case-label . +)))))
  (c-set-style "netlogo-java"))
(add-hook 'java-mode-hook 'my-java-mode-hook)}}}
```
