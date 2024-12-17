This page details the XML file format (.nlogox?) first introduced in NetLogo 7.0.

Note: all `CDATA` sections referenced in this page are modified to escape any instances of the closing `CDATA` tag `]]>` before saving, to ensure that the `CDATA` section does not end earlier than it should.

# File Format

The NetLogo XML file format is a standard XML document, using UTF-8 encoding and conforming to the XML 1.0 standard. The root element is `model`, which is defined as follows:

```
<model>
  attributes
    version    :: String
    snapToGrid :: Boolean
  children
    <code>
    <widgets>
    <info>
    <turtleShapes>
    <linkShapes>
    <previewCommands>
    <experiments>
    <hubNetClient>
    <systemDynamics>
    <openTempFiles>
    <resources>
```

The `model` element can have any number of children, but if a section is specified more than once, only the last occurrence in the file will be used to load the model.

## Code

The `code` element contains the text from the Code Tab, and is defined as follows:

```
<code>
  attributes
    None
  children
    source :: CDATA
```

## Widgets

The `widgets` element contains the widgets on the Interface Tab, and is defined as follows:

```
<widgets>
  attributes
    None
  children
    <button>
    <slider>
    <view>
    <view3d>
    <monitor>
    <switch>
    <plot>
    <chooser>
    <output>
    <input>
    <note>
```

The `widgets` element must contain at least a `view` or `view3d` widget, but it can have any number of other widgets with any number of repetitions. The widget elements are defined as follows:

### Button

```
<button>
  attributes
    x                    :: Integer
    y                    :: Integer
    width                :: Integer
    height               :: Integer
    forever              :: Boolean
    kind                 :: "observer" | "turtle" | "patch" | "link"
    disableUntilTicks    :: Boolean
    (optional) display   :: String
    (optional) actionKey :: Char
  children
    source :: CDATA
```

### Slider

```
<slider>
  attributes
    x                   :: Integer
    y                   :: Integer
    width               :: Integer
    height              :: Integer
    min                 :: String
    max                 :: String
    default             :: Double
    step                :: String
    direction           :: "horizontal" | "vertical"
    (optional) display  :: String
    (optional) variable :: String
    (optional) units    :: String
  children
    None
```

### View

```
<view>
  attributes
    x                           :: Integer
    y                           :: Integer
    width                       :: Integer
    height                      :: Integer
    minPxcor                    :: Integer
    maxPxcor                    :: Integer
    minPycor                    :: Integer
    maxPycor                    :: Integer
    patchSize                   :: Double
    wrappingAllowedX            :: Boolean
    wrappingAllowedY            :: Boolean
    fontSize                    :: Integer
    updateMode                  :: Integer
    showTickCounter             :: Boolean
    frameRate                   :: Double
    (optional) tickCounterLabel :: String
  children
    None
```

### 3D View

```
<view3d>
  attributes
    x                           :: Integer
    y                           :: Integer
    width                       :: Integer
    height                      :: Integer
    minPxcor                    :: Integer
    maxPxcor                    :: Integer
    minPycor                    :: Integer
    maxPycor                    :: Integer
    minPzcor                    :: Integer
    maxPzcor                    :: Integer
    patchSize                   :: Double
    wrappingAllowedX            :: Boolean
    wrappingAllowedY            :: Boolean
    wrappingAllowedZ            :: Boolean
    fontSize                    :: Integer
    updateMode                  :: Integer
    showTickCounter             :: Boolean
    frameRate                   :: Double
    (optional) tickCounterLabel :: String
  children
    None
```

### Monitor

```
<monitor>
  attributes
    x                  :: Integer
    y                  :: Integer
    width              :: Integer
    height             :: Integer
    precision          :: Integer
    fontSize           :: Integer
    (optional) display :: String
  children
    None
```

### Switch

```
<switch>
  attributes
    x                   :: Integer
    y                   :: Integer
    width               :: Integer
    height              :: Integer
    on                  :: Boolean
    (optional) display  :: String
    (optional) variable :: String
  children
    None
```

### Plot

```
<plot>
  attributes
    x                  :: Integer
    y                  :: Integer
    width              :: Integer
    height             :: Integer
    xMin               :: Double
    xMax               :: Double
    yMin               :: Double
    yMax               :: Double
    autoplot           :: Boolean
    legend             :: Boolean
    (optional) display :: String
    (optional) xAxis   :: String
    (optional) yAxis   :: String
  children
    <setupCode>
    <updateCode>
    <pen>

<setupCode>
  attributes
    None
  children
    source :: CDATA

<updateCode>
  attributes
    None
  children
    source :: CDATA

<pen>
  attributes
    display  :: String
    interval :: Double
    mode     :: Integer
    color    :: Integer
    legend   :: Boolean
  children
    <setupCode>
    <updateCode>
```

### Chooser

```
<chooser>
  attributes
    x                   :: Integer
    y                   :: Integer
    width               :: Integer
    height              :: Integer
    current             :: Integer
    (optional) display  :: String
    (optional) variable :: String
  children
    <choice>

<choice>
  attributes
    type  :: String
    value :: Any
  children
    None

<choice> (if type == "list")
  attributes
    type :: "list"
  children
    <value>

<value>
  attributes
    value :: Any
  children
    None
```

### Output

```
<output>
  attributes
    x        :: Integer
    y        :: Integer
    width    :: Integer
    height   :: Integer
    fontSize :: Integer
  children
    None
```

### Input

```
<input>
  attributes
    x                   :: Integer
    y                   :: Integer
    width               :: Integer
    height              :: Integer
    multiline           :: Boolean
    type                :: String
    (optional) variable :: String
  children
    value :: CDATA
```

### Note

```
<note>
  attributes
    x           :: Integer
    y           :: Integer
    width       :: Integer
    height      :: Integer
    fontSize    :: Integer
    color       :: Double
    transparent :: Boolean
  children
    text :: CDATA
```

## Info

The `info` element contains the text from the Info Tab, and is defined as follows:

```
<info>
  attributes
    None
  children
    text :: CDATA
```

## Turtle Shapes

The `turtleShapes` element contains the shapes created in the Turtle Shapes Editor, and is defined as follows:

```
<turtleShapes>
  attributes
    None
  children
    <shape>

<shape>
  attributes
    name               :: String
    rotatable          :: Boolean
    editableColorIndex :: Integer
  children
    <circle>
    <line>
    <polygon>
    <rectangle>
```

Each compound shape can contain any number of simpler shapes, which are defined as follows:

### Circle

```
<circle>
  attributes
    color    :: 32-bit packed RGBA
    filled   :: Boolean
    marked   :: Boolean
    x        :: Integer
    y        :: Integer
    diameter :: Integer
  children
    None
```

### Line

```
<line>
  attributes
    color  :: 32-bit packed RGBA
    marked :: Boolean
    startX :: Integer
    startY :: Integer
    endX   :: Integer
    endY   :: Integer
  children
    None
```

### Polygon

```
<polygon>
  attributes
    color  :: 32-bit packed RGBA
    filled :: Boolean
    marked :: Boolean
  children
    <point>

<point>
  attributes
    x :: Integer
    y :: Integer
  children
    None
```

### Rectangle

```
<rectangle>
  attributes
    color  :: 32-bit packed RGBA
    filled :: Boolean
    marked :: Boolean
    startX :: Integer
    startY :: Integer
    endX   :: Integer
    endY   :: Integer
  children
    None
```

## Link Shapes

The `linkShapes` element contains the shapes created in the Link Shapes Editor, and is defined as follows:

```
<linkShapes>
  attributes
    None
  children
    <shape>

<shape>
  attributes
    name      :: String
    curviness :: Double
  children
    <line>
    <indicator>

<line>
  attributes
    x       :: Double
    visible :: Boolean
  children
    <dash>

<dash>
  attributes
    value :: Float
  children
    None

<indicator>
  attributes
    None
  children
    <shape> ; this refers to a turtle shape, see section "Turtle Shapes"
```

## Preview Commands

The `previewCommands` element contains the text from the Preview Commands Editor, and is defined as follows:

```
<previewCommands>
  attributes
    None
  children
    text :: CDATA
```

## BehaviorSpace Experiments

The `experiments` element contains the BehaviorSpace experiments created in the model, and is defined as follows:

```
<experiments>
  attributes
    None
  children
    <experiment>

<experiment>
  attributes
    name                 :: String
    repetitions          :: Integer
    sequentialRunOrder   :: Boolean
    runMetricsEveryStep  :: Boolean
    (optional) timeLimit :: Integer
  children
    <preExperiment>
    <setup>
    <go>
    <postRun>
    <postExperiment>
    <exitCondition>
    <runMetricsCondition>
    <metrics>
    <constants>
    <subExperiments>
```

The `experiment` element can contain any number of children, but if an element is specified more than once, only the last occurrence in the file will be used to load the experiment.

### Pre-experiment Commands

```
<preExperiment>
  attributes
    None
  children
    source :: CDATA
```

### Setup Commands

```
<setup>
  attributes
    None
  children
    source :: CDATA
```

### Go Commands

```
<go>
  attributes
    None
  children
    source :: CDATA
```

### Post-run Commands

```
<postRun>
  attributes
    None
  children
    source :: CDATA
```

### Post-experiment Commands

```
<postExperiment>
  attributes
    None
  children
    source :: CDATA
```

### Exit Condition

```
<exitCondition>
  attributes
    None
  children
    source :: CDATA
```

### Run Metrics Condition

```
<runMetricsCondition>
  attributes
    None
  children
    source :: CDATA
```

### Metrics

```
<metrics>
  attributes
    None
  children
    <metric>

<metric>
  attributes
    None
  children
    source :: CDATA
```

### Constants

```
<constants>
  attributes
    None
  children
    <steppedValueSet>
    <enumeratedValueSet>

<steppedValueSet>
  attributes
    variable :: String
    first    :: Decimal
    step     :: Decimal
    last     :: Decimal
  children
    None

<enumeratedValueSet
  attributes
    variable :: String
  children
    <value>

<value>
  attributes
    value :: Any
  children
    None
```

### Sub-experiments

```
<subExperiments>
  attributes
    None
  children
    <subExperiment>

<subExperiment>
  attributes
    None
  children
    <steppedValueSet>
    <enumeratedValueSet>
```

## HubNet Client

The `hubNetClient` element contains the widgets created in the HubNet Client Editor, and is defined as follows:

```
<hubNetClient>
  attributes
    None
  children
    <button>
    <slider>
    <view>
    <view3d>
    <monitor>
    <switch>
    <plot>
    <chooser>
    <output>
    <input>
    <note>
```

## System Dynamics

The `systemDynamics` element contains the figures created in the System Dynamics Modeler, and is defined as follows:

```
<systemDynamics>
  attributes
    dt :: Double
  children
    <stock>
    <converter>
    <reservoir>
    <binding>
    <rate>
```

The `systemDynamics` element can contain any number of figures, which are defined as follows:

### Stock

```
<stock>
  attributes
    name          :: String
    initialValue  :: String
    allowNegative :: Boolean
    centerX       :: Integer
    centerY       :: Integer
    startX        :: Integer
    startY        :: Integer
  children
    None
```

### Converter

```
<converter>
  attributes
    name       :: String
    expression :: String
    centerX    :: Integer
    centerY    :: Integer
    startX     :: Integer
    startY     :: Integer
  children
    None
```

### Reservoir

```
<reservoir>
  attributes
    centerX :: Integer
    centerY :: Integer
    startX  :: Integer
    startY  :: Integer
  children
    None
```

### Binding Connection

```
<binding>
  attributes
    startX      :: Integer
    startY      :: Integer
    endX        :: Integer
    endY        :: Integer
    startFigure :: Integer
    endFigure   :: Integer
  children
    None
```

### Rate Connection

```
<rate>
  attributes
    name                     :: String
    expression               :: String
    bivalent                 :: Boolean
    startX                   :: Integer
    startY                   :: Integer
    endX                     :: Integer
    endY                     :: Integer
    startFigure              :: Integer
    endFigure                :: Integer
    (if points == 3) middleX :: Integer
    (if points == 3) middleY :: Integer
  children
    None
```

## Open Temporary Files

The `openTempFiles` element contains a list of temporary files that were open when the model was last saved, and is defined as follows:

```
<openTempFiles>
  attributes
    None
  children
    <file>

<file>
  attributes
    path :: String
  children
    None

```

## Resources

The `resources` element contains the external files bundled with a model, and is defined as follows:

```
<resources>
  attributes
    None
  children
    <resource>

<resource>
  attributes
    name      :: String
    extension :: String
  children
    data :: CDATA
```

All resource data is stored as Base64-encoded strings.