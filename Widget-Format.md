A blank line separates widgets from each other.

The first line of the widget indicates the widget type.

The rest of the widget is fields separated by newlines (with the exception of pens, as below).  Each line can be one of the following types:
* Integer - Any positive or negative, though usually positive is needed
* Double - Any positive or negative double floating point
* Reserved - Used in the past, but no longer
* Boolean
  * numeric - 1/0 == true/false
  * string - true/false == true/false
  * T/Nil - T/NIL == true/false
  * reverse - 0/1 = true/false
* Set - List of valid inputs (Boolean could be seen as a specific form of this)
* String - Any input available
  * All code is escaped (new lines get turned into \n)
  * When multiple strings appear on one line, they are quoted to allow spaces, in which case " characters are turned into \"
* Other - as specified below

## View

The view includes settings for the 2D view, as well as some information about the underlying world.

```text
GRAPHICS-WINDOW
Integer     // left
Integer     // top
Integer     // right
Integer     // bottom
Reserved    // USED TO BE: maxPxCor or -1
Reserved    // USED TO BE: maxPyCor or -1
Double      // patchsize
Reserved    // shapes on, not used
Integer     // font size
Reserved    // hex settings
Reserved    // and
Reserved    // exactDraw
Reserved    // not used
Boolean     // wrappingAllowedInX
Boolean     // wrappingAllowedInY
Reserved    // thin turtle pens!  Always on
Integer     // minPxcor
Integer     // maxPxcor
Integer     // minPycor
Integer     // maxPycor
0/1         // Update Mode, 0 = Continuous, 1 = Tick Based
Reserved    // Update Mode repeated
Boolean     // showTickCounter
String      // tick counter label
Double      // frame rate (defaults to 30)
```

## Buttons

```text
BUTTON
Integer       // left
Integer       // top
Integer       // right
Integer       // bottom
String        // display
String        // code to execute (collapse to be inline)
T/Nil Boolean // forever?
Reserved
Reserved
String        // buttonType
Reserved
String        // actionkey
Reserved
Reserved
Numeric Boolean // 1 means "always enable"; 0 means "disable until ticks start" (defaults to 1)
```

## Plots

```text
PLOT
Integer             // left
Integer             // top
Integer             // right
Integer             // bottom
String              // display
String              // xaxis
String              // yaxis
Double              // xmin
Double              // xmax
Double              // ymin
Double              // ymax
true/false Boolean  // autoploton
true/false Boolean  // legend on
String String       // Two quoted code lines, defaults to "" ""
```

### Plot pens

Pens are made up of one line each with space separated values, the values are of the following types
* display - quoted string
* interval - double
* mode - integer
* color - integer
* inLegend - boolean (true/false)
* setupCode - quoted, escaped, string
* updateCode - quoted, escaped, string
```text
PENS
display interval mode color inLegend setupCode updateCode
display interval mode color inLegend setupCode updateCode
...
```

## Text boxes

```text
TEXTBOX
Integer  // left
Integer  // top
Integer  // right
Integer  // bottom
String   // display
Integer  // font size
Double   // color
Boolean  // transparent
```

## Switches

```text

SWITCH
Integer          // left
Integer          // top
Integer          // right
Integer          // bottom
String           // display
String           // varname
Inverted Boolean // on (1 is off, 0 is on)
Reserved
Reserved
```

## Choosers

```text
CHOOSER
Integer  // left
Integer  // top
Integer  // right
Integer  // bottom
String   // display
String   // varname
String   // choices as a list of logo objects
Integer  // current choice
```

## Sliders

```text
SLIDER
Integer  // left
Integer  // top
Integer  // right
Integer  // bottom
String   // display
String   // varname
String   // min
String   // max
Double   // default
String   // step
Reserved
String   // units
VERTICAl/HORIZONTAL // orientation
```

## Monitors

```text
MONITOR
Integer  // left
Integer  // top
Integer  // right
Integer  // bottom
String   // display
String   // source
Integer  // precision
Reserve
Integer  // font size
```

## Output area

```text
OUTPUT
Integer // left
Integer // top
Integer // right
Integer // bottom
Integer // font size
```

## Input boxes

Valid input box types are "Number", "String", "String (reporter)", "String (command)", "Color" with values being of the types Double, String, String, String, Integer respectively
```text
INPUTBOX
Integer   // left
Integer   // top
Integer   // right
Integer   // bottom
String    // varname
String    // value
Boolean   // multiline
Reserved
String    // inputboxtype
```