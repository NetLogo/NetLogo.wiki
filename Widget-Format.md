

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