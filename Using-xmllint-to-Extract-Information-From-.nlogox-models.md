[xmllint](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html) comes with the MacOS terminal, and is easily installed in Linux if needed.

It can validate and do other great things with xml files.

This document shows you some of the ways it can be used to extract info from an nlogox file.

## Extracting single nodes

the --xpath option can be used to extract path data
```bash
xmllint --xpath '/model/code' mymodel.nlogox 
outputs the the code tag
```

 "//tag-name" is a shortcut indicating all nodes with the said tag, wherever they are.

So the previous command can be simplified to

```bash
xmllint --xpath '//code' mymodel.nlogox
```

You can extract the text of a node using the text() command
```bash
xmllint --xpath "//previewCommands/text()" mymodel.nlogox
```
```output
setup repeat 75 [ go ]
```

similarly for a note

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
