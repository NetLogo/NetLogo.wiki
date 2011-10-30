= NetLogo coding standards =

In descending order of importance:

== TABS ==

For Scala code, we don't use tab characters at all. Indent in increments of two spaces.

For Java code, you must set the tab width in your editor to 4.

How to do this varies from editor to editor.  Below are instructions for different
editors.  (If your editor isn't listed, please add instructions for it!)

=== Emacs ===

If you're using Emacs, put this in your .emacs file:
{{{
  (defun my-java-mode-hook ()
    (setq tab-width 4)
    (setq indent-tabs-mode t)
    (local-set-key (kbd "RET") 'newline-and-indent)
    (c-add-style
     "netlogo-java"
     '(
       (c-basic-offset . 4)
       (c-comment-only-line-offset . 0)
       (c-hanging-comment-starter-p . nil)
       (c-offsets-alist . ((substatement-open . 0)
                           (inline-open . 0)
                           (inline-close . 0)
                           (case-label . +)))))
    (c-set-style "netlogo-java"))
  (add-hook 'java-mode-hook 'my-java-mode-hook)
}}}

Some other stuff you may want to include:
{{{
 (global-font-lock-mode)  ;; colorizes code
 (setq line-number-mode 1)  ;; show what line # you're on
 (setq next-line-add-newlines nil)  ;; don't add blank lines to end of file
 (define-key global-map "\C-c\C-k" 'compile) ;; add shortcut for M-x compile
 (setq compile-command "cd ~/netlogo ; make")  ;; set appropriate command for M-x compile
 (setq compilation-window-height 15)  ;; make enough room to see output of M-x compile
}}}
=== Eclipse ===

An xml file that you can import into Eclipse, that should set almost all of the formatting defaults to the NetLogo standards, is in CVS, at netlogo/devel/NetLogo_EclipseStyle.xml

To install the file, go to Project Properties -> Java Code Style -> Formatter -> Import.

To format your code, select it, then go to Source -> Format, or [CTRL+SHIFT+F]. (On a Mac, Shift-Command-F.)

== IMPORT ==

Never, ever use "*" to import a whole package full of names.

At one time, we didn't use "import" at all.  Now we're in transition
to using it some.  Different parts of the code aren't consistent with
each other about this.  Generally, I (Seth) think import should be
used judiciously, rather than importing all or most classes.

== BRACES ==

Our standard brace style is:
* curly braces are always on a line all by themselves
* always use braces around the bodies of for, if/else, while,
etc., even if it's only around one line of code
* braces are not themselves indented

So for example:
{{{
    if( condition )
    {
        action() ;
    }
}}}

== SPACING ==

There's quite a bit of variation here, but the style used in most of
the existing code looks like this:
{{{
    void baz()
    {
        if( foo() && bar( 3 , 4 ) && ( (Quux) c ).baz() )
        {
            a = b + c ;
            String[] strings = new String[ 0 ] ;
            strings[ 0 ] = "foo" ;
}}}
Basically there are spaces inserted to separate just about everything
from everything else, the only exceptions being:
* for empty parameter lists we write () instead of ( )
* there is no space between an identifier and a left parenthesis, e.g.
  if( foobar( ...
* no spaces in a typecast's parens, e.g. (int) not ( int )
* same rules for square brackets as parens

== WIDTH ==
Up to 100 characters is OK.

Some old files are wrapped at around 80.

Anything over about 120 is really unacceptable.
