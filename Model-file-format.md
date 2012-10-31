This is an informal specification of the `.nlogo` format.

A model file contains 11 sections, separated by `@#$#@#$#@` dividers.

The individual sections vary in format.

```text
code
@#$#@#$#@
interface
@#$#@#$#@
info
@#$#@#$#@
turtle shapes
@#$#@#$#@
NetLogo version
@#$#@#$#@
preview commands
@#$#@#$#@
system dynamics modeler
@#$#@#$#@
BehaviorSpace
@#$#@#$#@
HubNet client
@#$#@#$#@
link shapes
@#$#@#$#@
model settings
@#$#@#$#@
reserved by Michelle
@#$#@#$#@
```

## Code

This includes exactly the text that will appear in the Code tab.

## Widgets

This includes all the information about what appears in the Interface tab.

```text
GRAPHICS-WINDOW
x-coord of upper left corner
y-coord of upper left corner
x-coord of lower right corner?
y-coord of lower right corner?
?
?
patch size in pixels
?
font size
?
?
?
?
world wrap horiz on?
world wrap vert on?
?
min-pxcor
max-pxcor
min-pycor
max-pycor
?
?
?
tick counter label name
frame rate
```

Information about each interface widget follows after a single blank line. They are each separated by blank lines. The whole section ends with a blank line.

```text
SLIDER
x-coord of upper left corner
y-coord of upper left corner
x-coord of lower right corner?
y-coord of lower right corner?
display-name unused?
var-name
min-value
max-value
default-value
increment
?
name of units or NIL
HORIZONTAL or VERTICAL

SWITCH
x-coord of upper left corner
y-coord of upper left corner
x-coord of lower right corner?
y-coord of lower right corner?
display-name unused?
var-name
WHY IS THIS ONE IF THE SWITCH IS OFF? ANYWAY, THAT'S THE DEAL WITH THIS LINE. '''0=ON, 1=OFF. WTF.'''
?
?
```
...more widgets. Play around and take a look for the format, or consult the `load` and `save` methods in the NetLogo source code.

## Info

All of the text that goes in the Info tab.

```text
VERSION
-------
$Id$


WHAT IS IT?
...
```

## Turtle shapes

Turtle shapes go here. Strangely, if you don't use any shapes but the available defaults, this can be empty. But once you save a custom shape, this populates with lots and lots of shapes, looks like the whole library plus your custom ones.

```text
name-of-shape
rotatable?
number of color (its order in the editor's chooser) that is changable in the shape
```

Then, any number of component pieces of the shape, in a line-by-line format that's something like:

```text
shape-type color-as-int some-bools some-numbers
```

## Version

NetLogo version this model was last saved in.

## Preview commands

These are used to generate PNG-format preview images for the models library.

## System dynamics modeler

The exact format comes from JHotDraw.

## BehaviorSpace

BehaviorSpace experiment specifications, in XML format.  (The DTD for the XML is in the Git repo somewhere.)

## HubNet client

Widgets in the same format used for the Interface tab.

## Link shapes

## Model settings

Right now, just whether snap-to-grid is on, it looks like.
