This page details the XML file format (.nlogox?) first introduced in NetLogo 7.0.

# File Format

The NetLogo XML file format is a standard XML document, using UTF-8 encoding and conforming to the XML 1.0 standard. The root element is `model`, which contains the attributes `version: String` and `snapToGrid: Boolean`. The children of the `model` element correspond to the sections in the original [.nlogo format](https://github.com/NetLogo/NetLogo/wiki/File-%28.nlogo%29-and-Widget-Format).

Note: all `CDATA` sections referenced in this page are modified to escape any instances of the closing `CDATA` tag `]]>` before saving, to ensure that the `CDATA` section does not end earlier than it should.

## Code

The first section element is `code`, which contains the text from the Code Tab as a child, enclosed in a `CDATA` section.

## Widgets

The second section element is `widgets`, which contains the widgets on the Interface Tab. Each widget is represented by a named element that contains attributes and children to represent its editable properties. Each widget element contains `left: Integer`, `top: Integer`, `right: Integer`, and `bottom: Integer` attributes, to represent its position and size. All other attributes and children are specific to each widget, detailed in the following sections:

### Button

The `button` element contains the additional attributes `forever: Boolean`, `kind: AgentKind`, and `disableUntilTicks: Boolean`. It also contains the attributes `display: String` and `actionKey: Char`, if they are defined. The `button` element contains its source code as a child, enclosed in a `CDATA` section.

### Slider

The `slider` element contains the additional attributes `min: String`, `max: String`, `default: Double`, `step: String`, and `direction: Direction`. It also contains the attributes `display: String`, `variable: String`, and `units: String`, if they are defined.

### View

The `view` element contains the additional attributes `minPxcor: Integer`, `maxPxcor: Integer`, `minPycor: Integer`, `maxPycor: Integer`, `patchSize: Double`, `wrappingAllowedX: Boolean`, `wrappingAllowedY: Boolean`, `fontSize: Integer`, `updateMode: UpdateMode`, `showTickCounter: Boolean`, and `frameRate: Double`. It also contains the attribute `tickCounterLabel: String`, if it is defined.

### 3D View

The `view3d` element is the same as the `view` element, with the addition of the attributes `minPzcor: Integer`, `maxPzcor: Integer`, and `wrappingAllowedZ: Boolean`.

### Monitor

The `monitor` element contains the additional attributes `precision: Integer` and `fontSize: Integer`. It also contains the attribute `display: String`, if it is defined.

### Switch

The `switch` element contains the additional attribute `on: Boolean`. It also contains the attributes `display: String` and `variable: String`, if they are defined.

### Plot

The `plot` element contains the additional attributes `xMin: Double`, `xMax: Double`, `yMin: Double`, `yMax: Double`, `autoplot: Boolean`, and `legend: Boolean`. It also contains the attributes `display: String`, `xAxis: String`, and `yAxis: String`, if they are defined. Its setup code and update code are contained in its child elements `setupCode` and `updateCode` respectively, each of which contains the source code as a child, enclosed in a `CDATA` section. The `plot` element also contains its pens as child elements, each of which is represented by a `pen` element. The `pen` element has the attributes `display: String`, `interval: Double`, `mode: Integer`, `color: Integer`, and `legend: Boolean`. Its setup code and update code are contained its child elements, defined identically to the `plot` element.

### Chooser

The `chooser` element contains the additional attribute `current: Integer`. It also contains the attributes `display: String` and `variable: String`, if they are defined. Its choices are contained in its children, each represented by a `choice` element. The `choice` element contains the attributes `type: String` and `value: AnyRef`. If `type` is `list`, the `choice` element instead contains its values as children, each represented by a `value` element, which contains the attribute `value: AnyRef`.

### Output

The `output` element contains the additional attribute `fontSize: Integer`.

### Input

The `input` element contains the additional attributes `multiline: Boolean` and `type: String`. It also contains the attribute `variable: String`, if it is defined. It has one child element, which is a string representation of its value, enclosed in a `CDATA` section.

### Note

The `note` element contains the additional attributes `fontSize: Integer`, `color: Double`, and `transparent: Boolean`. It has one child element, which is its text, enclosed in a `CDATA` section.

## Info

The third section element is `info`, which contains the text from the Info Tab as a child, enclosed in a `CDATA` section.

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