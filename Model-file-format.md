This is an informal description of the `.nlogo` format.

The file format has changed and grown over the years. The version described here is the one used by NetLogo 5.x and by NetLogo Web. (NetLogo 5.x is forgiving about some deviations from this format, but the NetLogo Web model reader [from the NetLogo-Headless repo] is not.)

A conforming model file contains exactly 12 sections, separated by `@#$#@#$#@` dividers.

The individual sections vary in format.

```text
Code tab
@#$#@#$#@
Interface tab   
@#$#@#$#@
Info tab
@#$#@#$#@
turtle shapes
@#$#@#$#@
NetLogo version
@#$#@#$#@
preview commands
@#$#@#$#@
System Dynamics Modeler
@#$#@#$#@
BehaviorSpace
@#$#@#$#@
HubNet client
@#$#@#$#@
link shapes
@#$#@#$#@
model settings
@#$#@#$#@
DeltaTick
@#$#@#$#@
```

## Code

This includes exactly the text that will appear in the Code tab.

## Widgets

This includes all the information about what appears in the Interface tab.  See [[ Widget Format ]]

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

## DeltaTick

relates to a now-abandoned experimental project. should be left empty.
