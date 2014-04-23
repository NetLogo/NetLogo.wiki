This is a formal specification of the `.nlogo` format for version 5.0.5 and tortoise.  While the 5.x line of JVM netlogo is forgiving about some deviations from this format, the tortoise compiler is not.

A conforming model file contains exactly 12 sections, separated by `@#$#@#$#@` dividers.

The individual sections vary in format.

```text
Code
@#$#@#$#@
Interface   
@#$#@#$#@
Info
@#$#@#$#@
Turtle Shapes
@#$#@#$#@
Version
@#$#@#$#@
Preview Commands
@#$#@#$#@
System Dynamics
@#$#@#$#@
Behavior Space
@#$#@#$#@
HubNet Client
@#$#@#$#@
Link Shapes
@#$#@#$#@
Model Settings
@#$#@#$#@
Delta Tick
@#$#@#$#@
```

## Code

This includes exactly the text that will appear in the Code tab.

## Widgets

This includes all the information about what appears in the Interface tab.  See [[ Widget Format ]]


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

All of the text that goes in the Info tab.  This tab uses markdown for display.  The default is:

```text
## WHAT IS IT?

(a general understanding of what the model is trying to show or explain)

## HOW IT WORKS

(what rules the agents use to create the overall behavior of the model)

## HOW TO USE IT

(how to use the model, including a description of each of the items in the Interface tab)

## THINGS TO NOTICE

(suggested things for the user to notice while running the model)

## THINGS TO TRY

(suggested things for the user to try to do (move sliders, switches, etc.) with the model)

## EXTENDING THE MODEL

(suggested things to add or change in the Code tab to make the model more complicated, detailed, accurate, etc.)

## NETLOGO FEATURES

(interesting or unusual features of NetLogo that the model uses, particularly in the Code tab; or where workarounds were needed for missing features)

## RELATED MODELS

(models in the NetLogo Models Library and elsewhere which are of related interest)

## CREDITS AND REFERENCES

(a reference to the model's URL on the web if it has one, as well as any other necessary credits, citations, and links)
...
```

## Turtle shapes

Turtle shapes go here. If empty, netlogo provides with the default shapes.  However, once you specify a shape, it includes them all.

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

NetLogo version this model was last saved in.  Generally uses the form:

```text
NetLogo <Major>.<Minor>.<Patch>
```

## Preview commands

These are used to generate PNG-format preview images for the models library.

## System dynamics modeler

The exact format comes from JHotDraw.

## BehaviorSpace

BehaviorSpace experiment specifications, in XML format.  (The DTD for the XML is in the Git repo somewhere.)

## HubNet client

Widgets in the same format used for the Interface tab.

## Link shapes

Like turtle shapes, but for links.

## Model settings

Right now, just whether snap-to-grid is on, it looks like.  More info needed here.
