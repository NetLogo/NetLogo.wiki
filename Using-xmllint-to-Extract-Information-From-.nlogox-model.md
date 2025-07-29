[xmllint](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html) comes with the MacOS terminal, and is easily installed in Linux if needed. It can validate and do other great things with xml files.

This document shows you some of the ways it can be used to extract info from an nlogox file.

## Extracting single nodes

the --xpath option can be used to extract path data. This command outputs the the code tag.

```Bash
xmllint --xpath '/model/code' mymodel.nlogox
```


The previous command can be simplified because "//tag-name" is a shortcut indicating all nodes with the said tag, wherever they are.

```bash
xmllint --xpath '//code' mymodel.nlogox
```

You can extract the text of a node using the text() command.
```bash
xmllint --xpath "//previewCommands/text()" mymodel.nlogox
```

```output
setup repeat 75 [ go ]
```

Similarly for a note:

```bash
xmllint --xpath "//note/text()"  mymodel.nlogox
```

```output
Click SETUP and then GO.
```

Here are bash aliases for extracting sections of a model
```bash
alias mcode=" xmllint --xpath '/model/code' "
alias mwidgets=" xmllint --xpath '/model/widgets' "
alias minfo=" xmllint --xpath '/model/info' "
alias mturtles=" xmllint --xpath '/model/turtleShapes' "
alias mlinks=" xmllint --xpath '/model/linkShapes' "
alias mpreview=" xmllint --xpath '/model/previewCommands' "
```

## Handling Multiple Nodes
--xpath can return more than one node of a certain type

```bash
xmllint --xpath '/model/widgets/slider' mymodel.nlogox 
```

```output
<slider x="50" step="1" y="45" max="2000" width="266" display="num-turtles" height="50" min="1" direction="Horizontal" default="1500.0" variable="num-turtles"/>
<slider x="48" step="1" y="189" max="50" width="266" display="conic-constant" height="50" min="5" direction="Horizontal" default="40.0" variable="conic-constant"/>
```

You can count the nodes:

```bash
xmllint --xpath "count(//slider)" mymodel.nlogox
```

```output
2
```

You can  specify the value of an attribute to narrow the output:
```bash
xmllint --xpath "/model/widgets/slider[@variable='conic-constant']" mymodel.nlogox 
```

```output
<slider x="48" step="1" y="189" max="50" width="266" display="conic-constant" height="50" min="5" direction="Horizontal" default="40.0" variable="conic-constant"/>
```

You can select nodes by index, starting at 1:
```bash
xmllint --xpath "/slider[1]" mymodel.nlogox
```

```output
<slider x="50" step="1" y="45" max="2000" width="266" display="num-turtles" height="50" min="1" direction="Horizontal" default="1500.0" variable="num-turtles"/>
```

You can get all the values of an attribute:

```bash
xmllint --xpath "//slider/@variable" mymodel.nlogox
```

```output
 variable="num-turtles"
 variable="conic-constant"
```

```bash
xmllint --xpath "//turtleShapes/shape/@name" mymodel.nlogox
```

```output
 name="default"
 name="airplane"
 name="arrow"
 name="box"
 name="bug"
 name="butterfly"
 name="car"
 name="circle"
 name="circle 2"
 name="cow
 ...
```

## Exploring the file
You can explore the file using a shell with [special commands](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html#shell)

```bash
xmllint --shell mymodel.nlogox
```

--shell can also be used with "here" documents

List the widget nodes in order

```bash
xmllint --shell mymodel.nlogox <<EOF
du //widgets
exit
EOF
```

```output
/ > widgets
  view
  slider
  slider
  button
  button
  note
  monitor
  button
  button
  button
/ >
```


Dump information about the view (namespace, attributes, content):

```bash
xmllint --shell mymodel.nlogox <<EOF
du //widgets/view
exit
EOF
```


```output
/ > ELEMENT view
  ATTRIBUTE x
    TEXT
      content=375
  ATTRIBUTE wrappingAllowedX
    TEXT
      content=false
  ATTRIBUTE y
    TEXT
      content=15
  ATTRIBUTE frameRate
    TEXT
      content=30.0
  ...
  ATTRIBUTE maxPxcor
    TEXT
      content=80
  ATTRIBUTE minPxcor
    TEXT
      content=-80
/ > 