This is most illuminating if used as a key to the graffle, rather than read in order.

### `agent`

agents (observer, turtles, and patches) and agentsets, as well as the World object which is a class that collects a lot of agent-related functionality in one place

### `api`

the extensions API that lets users write their own commands and reporters in Java. also includes lots of "API"s that are only used internally — typically interfaces that are declared here but implemented in other packages

### `app`

The parts of the NetLogo GUI that are used only in the full application, not the applet -- menus, tabs, toolbars & their buttons, and so on.

### `awt`

GUI code that isn't NetLogo-specific, depending only on `java.awt`.  There's also a `swing` directory for similar code that uses `javax.swing`.

### `compiler`

Compiles NetLogo source to NetLogo byte code.  Also has the routines that parse Logo constant syntax and return Logo objects (e.g. to support `read` and `read-from-string`).

### `editor`

The syntax-highlighting code editor. Doesn't know NetLogo language details; those are added from `org.nlogo.window`.

### `generator`

Bytecode generator — generates JVM byte code from parsed and assembled NetLogo code.

### `gl.render` and `gl.view`

Code for the 3D view. `gl.render` depends only on JOGL; `gl.view` uses Swing too.

### `headless`

top-level classes of headless (command line, no GUI) support

### `hubnet`

HubNet. The GUI portions are divided into `hubnet.client` and `hubnet.server`, both of which depend on the low-level `connection`, `mirroring`, and `protocol` packages.

### `job`

classes for scheduling and executing "jobs" (of running NetLogo code)

### `lab` and `lab.gui`

BehaviorSpace

### `lex`

The part of the compiler that only lexes (that is, tokenizes) NetLogo code. This package is used for syntax highlighting as well as during compilation.

### `lite`

classes used only in applets or the embedded interface tab

### `log`

support for logging of end-user actions in the application (or embedded component) for research purposes

### `mc`

Stands for "Modeling Commons".  This code primarily relates to/performs the "Upload to Modeling Commons..." menu option.  Largely consists of a slew of dialog boxes and HTTP abstractions.

### `nvm`

Stands for "NetLogo Virtual Machine". This is the model execution engine. Important classes include Job, Context, and Activation. Context represents the current state of execution of a particular agent on a particular job. See also `org.nlogo.job`.

### `plot`

Plotting subsystem. Includes drawing code (which works under the headless AWT).

### `prim`

primitives which don't fall into any other categories, and which other classes have compile-time dependencies on. if a prim is here instead of `prim.etc`, it's because the compiler knows about it specifically and handles it specially somehow.

### `prim.dead`

primitives not in the language anymore, but still exist in stub form in order to support opening and converting models from old releases

### `prim.etc`

"normal" primitives that nothing has any compile-time dependencies on

### `prim.gui`

Primitives that depend on GUI classes.

### `prim.hubnet`, `prim.plot`, `prim.threed`

more primitives

### `properties`

code for editing items in the Interface tab (buttons and sliders and so forth)

### `render`

code for rendering turtles & patches in 2D

### `sdm`, `sdm.gui`

NetLogo's system dynamics (aka "aggregate" modeling tool). The top level classes are `HeadlessAggregateManager` and `GUIAggregateManager`.

### `shape`, `shape.editor`

Vector turtle shapes and the editor for creating them.

### `swing`

GUI code that isn't NetLogo-specific, but uses Swing.  There's also an `awt` directory for similar code that doesn't use Swing.

### `util`

Grab bag of misc non-GUI utility code -- nothing in here is supposed to be NetLogo-specific (nothing about models, agents, Logo, etc.). Don't put code here unless it's used from multiple packages.

### `widget`

This package represents an attempt to move the implementations of individual GUI widgets in the Interface tab to a separate package, outside of `window`, so that code that depends on `window` isn't depending on every individual widget implementation, either. At present, only a few widgets have so far been moved here.

### `window`

the parts of NetLogo's GUI that are used in both the applet and the full-blown application -- basically, the contents of the Interface tab

### `workspace`

holds the `AbstractWorkspace` class and related classes -- `AbstractWorkspace` implements the `Workspace` interface from the `nvm` package -- `Workspace` is supposed to represent a model that is open -- currently we can only have one open at a time so there's only one `Workspace` object, but eventually we plan to support multiple open models. `GUIWorkspace` (in the `window` package) and `HeadlessWorkspace` (in the `headless` package) both subclass `AbstractWorkspace`. `Workspace` has methods for retrieving many of the objects associated with a model, so it's kind of a central point for getting references to objects.