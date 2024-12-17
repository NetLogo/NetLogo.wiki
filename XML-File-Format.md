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

The fourth section element is `turtleShapes`, which contains the shapes defined in the Turtle Shapes Editor. Each is defined by a `shape` element, which contains the attributes `name: String`, `rotatable: Boolean`, and `editableColorIndex: Integer`. The children of a `shape` element represent the specific sub-shapes that make up a compound shape. The sub-shape options are as follows:

### Circle

The `circle` element contains the attributes `color: RgbColor`, `filled: Boolean`, `marked: Boolean`, `x: Integer`, `y: Integer`, and `diameter: Integer`.

### Line

The `line` element contains the attributes `color: RgbColor`, `marked: Boolean`, `startX: Integer`, `startY: Integer`, `endX: Integer`, and `endY: Integer`.

### Polygon

The `polygon` element contains the attributes `color: RgbColor`, `filled: Boolean`, and `marked: Boolean`. Its child elements are its points, each represented by a `point` element with the attributes `x: Integer` and `y: Integer`.

### Rectangle

The `rectangle` element contains the attributes `color: RgbColor`, `filled: Boolean`, `marked: Boolean`, `startX: Integer`, `startY: Integer`, `endX: Integer`, and `endY: Integer`.

## Link Shapes

The fifth section element is `linkShapes`, which contains the shapes defined in the Link Shapes Editor. Each is defined by a `shape` element, which contains the attributes `name: String` and `curviness: Double`. Its link lines are contained in its children, each represented by a `line` element. The `line` element contains the attributes `x: Double` and `visible: Boolean`. The `line` element's dash choices are contained in its children, each represented by a `dash` element with the attribute `value: Float`. A `shape` element has one additional child, its indicator shape, which is represented by an `indicator` element. The `indicator` element has one child, which is a `shape` element identical to that of a turtle shape (see Turtle Shapes section).

## Preview Commands

The sixth section element is `previewCommands`, which contains the text from the Preview Commands Editor as a child, enclosed in a `CDATA` section.

## BehaviorSpace Experiments

The seventh section element is `experiments`, which contains the BehaviorSpace experiments defined in the model, each represented by an `experiment` element. The `experiment` element contains the attributes `name: String`, `repetitions: Integer`, `sequentialRunOrder: Boolean`, and `runMetricsEveryStep: Boolean`. It also contains the attribute `timeLimit: Integer`, if it is not 0. The `experiment` element contains the following child elements, if they have been defined in the model:

### Pre-experiment Commands

The `preExperiment` element contains the pre-experiment commands as a child, enclosed in a `CDATA` section.

### Setup Commands

The `setup` element contains the setup commands as a child, enclosed in a `CDATA` section.

### Go Commands

The `go` element contains the go commands as a child, enclosed in a `CDATA` section.

### Post-run Commands

The `postRun` element contains the post-run commands as a child, enclosed in a `CDATA` section.

### Post-experiment Commands

The `postExperiment` element contains the post-experiment commands as a child, enclosed in a `CDATA` section.

### Exit Condition

The `exitCondition` element contains the exit condition as a child, enclosed in a `CDATA` section.

### Run Metrics Condition

The `runMetricsCondition` element contains the run metrics condition as a child, enclosed in a `CDATA` section.

### Metrics

The `metrics` element contains the output metrics reporters as children, each represented by a `metric` element. The `metric` element contains its source code as a child, enclosed in a `CDATA` section.

### Constants

The `constants` element contains the constant variables as children, each represented by a value set element. The value set element options are as follows:

#### Stepped Value Set

The `steppedValueSet` element contains the attributes `variable: String`, `first: BigDecimal`, `step: BigDecimal`, and `last: BigDecimal`.

#### Enumerated Value Set

The `enumeratedValueSet` element contains the attribute `variable: String` and its values as children, each represented by a `value` element, which contains the attribute `value: AnyRef`.

### Sub-experiments

The `subExperiments` element contains the sub-experiments as children, each represented by a `subExperiment` element. The `subExperiment` contains a list of value sets as children, each represented by one of the two value set options mentioned in the Constants section.

## HubNet Client

The eighth section element is `hubNetClient`, which contains the widgets defined in the HubNet Client Editor. Each widget is defined in the same way as an Interface Tab widget (see Widgets section).

## System Dynamics

_This section is unfinished, fill it out once it's ready_