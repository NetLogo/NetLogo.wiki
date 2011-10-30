= Architecture =

The NetLogo code is arranged in three broad layers of increasing functionality: headless, applet, and application.

== Packages ==

NetLogo's packages are arranged in ascending levels of increasing functionality.
Packages from a lower level are not allowed to have any compile-time dependencies
on packages at a higher level.

Note that the dependencies are transitive, so if A may depend on B and
B may depend on C, then it's implicitly allowed for A to depend on C, too.

The real structure is more detailed than that.  The full list of what packages are
allowed to depend on what other packages is in Subversion in devel/depend.graffle
(view/edit with the Mac application OmniGraffle; ask a Mac developer for a PDF if
you need one). The same structure in text form is in bin/Build.scala (the structure
is also used at build time to determine what packages need recompiling, based
on which source files are dirty).

=== checking dependencies ===

If you run "make depend", a Classycle script will check the source tree
against the allowable dependencies listed in bin/Build.scala and make sure
that it complies.  You can use this to double-check your code for violations
before committing.

=== dependency injection ===

In the graffle, you'll see that many packages have no packages depending on them
at compile-time. That's because some dependencies that exist at runtime are 
assembled using dependency injection, where the underlying technique used is
Java reflection. We use PicoContainer for dependency injection in high level packages
like app and headless. For jar size reasons we don't want the applet to depend on
PicoContainer though, so in lower packages we use a class called Femto that we wrote
ourselves for doing very basic, simple DI.

== Directory structure ==

The directory structure under src/org/nlogo is as follows.
This is a lot more illuminating if you use it as a key to the
dependency graffle, rather than trying to read it in alphabetical order.

=== agent ===
agents (observer, turtles, and patches) and agentsets, as well as the World object which is a class that collects a lot of agent-related functionality in one place
=== api ===
the extensions API that lets users write their own commands and reporters in Java. also includes lots of "APIs" that are only used internally — typically interfaces that are declared here but implemented in other packages

  app
    The parts of the NetLogo GUI that are used only in the
    full application, not the applet -- menus, tabs, toolbars
    & their buttons, and so on.
  awt
    GUI code that isn't NetLogo-specific.  There's also a swing
    directory for similar code that references Swing.
  compiler
    Compiles NetLogo source to NetLogo byte code.  Also has
    the routines that parse Logo constant syntax and return
    Logo objects (e.g. to support "read" and "read-from-string").
  editor
    The syntax-highlighting code editor. Doesn't know NetLogo
    language details; those get added in org.nlogo.colorize.
  generator
    Bytecode generator — generates JVM byte code from parsed
    and assembled NetLogo code.
  gl.view,gl.render
    Code for the 3D view. gl.render depends only on JOGL not on
    Swing; gl.view integrates with Swing.
  headless
    top-level classes of headless (command line, no GUI) support
  hubnet
    Code for computer HubNet. The GUI portions are divided into hubnet.client
    and hubnet.server, both of which depend on the low-level connection,
    mirroring, and protocol packages.
  job
    Classes for scheduling and executing "jobs" (of running NetLogo code)
  lab, lab.gui
    The BehaviorSpace tool.
  lex
    The part of the compiler that only lexes (that is, tokenizes) NetLogo
    code. This package is used for syntax highlighting as well as during
    compilation.
  lite
    classes used only in applets or the embedded interface tab
  log
    support for logging of end-user actions in the application (or embedded component) for research purposes
  nvm
    Stands for "NetLogo Virtual Machine" -- this is the execution
    engine; main classes Job, Context, and Activation;
    Context represents the current state of execution of a particular
    agent on a particular job. see also org.nlogo.job
  plot
    Plotting subsystem. Includes drawing code (which works under the
    headless AWT).
  prim
    primitives which don't fall into any other categories, and which
    other classes have compile-time dependencies on. if a prim is
    here instead of prim.etc, it's because the compiler knows about
    it specifically and handles it specially somehow.
  prim.dead
    primitives not in the language anymore, but still exist in stub form
    in order to support opening and converting models from old releases
  prim.etc
    "normal" primitives that nothing has any compile-time dependencies on
  prim.gui
    Primitives that depend on GUI classes.
  prim.hubnet,prim.plot,prim.threed
    more primitives
  properties
    code for editing items in the Interface tab (buttons and
    sliders and so forth)
  render
    code for rendering turtles & patches in 2D
  sdm, sdm.gui
    NetLogo's system dynamics (aka "aggregate" modeling tool. The top
    level classes are HeadlessAggregateManager and GUIAggregateManager.
  shape, shape.editor
    Vector turtle shapes and the editor for creating them.
  swing
    GUI code that isn't NetLogo-specific, but uses Swing.  There's also
    an awt directory for similar code that doesn't use Swing.
  util
    Grab bag of misc non-GUI utility code -- nothing in here is
    supposed to be NetLogo-specific (nothing about models, agents,
    Logo, etc.). Don't put code here unless it's used from multiple
    packages.
  window
    the parts of NetLogo's GUI that are used in both the applet
    and the full-blown application -- basically, the contents of
    the Interface tab
  workspace
    holds the AbstractWorkspace class and related classes --
    AbstractWorkspace implements the Workspace interface from the
    nvm package -- Workspace is
    supposed to represent a model that is open -- currently we can
    only have one open at a time so there's only one Workspace object,
    but eventually we plan to support multiple open models.
    GUIWorkspace (in the window package) and HeadlessWorkspace
    (in the headless package) both subclass AbstractWorkspace.
    Workspace has methods for retrieving many of the
    objects associated with a model, so it's kind of a central point
    for getting references to objects.

== Main classes ==

NetLogo can run as an application (org.nlogo.app.App), or as an embedded
component (org.nlogo.lite.InterfaceComponent),
or in a saved applet (org.nlogo.lite.Applet),
or headlessly (org.nlogo.headless.Main, org.nlogo.headless.Workspace,
and the undocumented org.nlogo.headless.Shell).

The reduced set of classes needed by the applet are in NetLogoLite.jar
-- this is a subset of what's in NetLogo.jar.  NetLogoLite.jar is what
users must put on their web servers in order to publish NetLogo
applets on the web.

There are a number of places in the code where we need to do something
special to decouple classes from each other in so that the applet can
run without the application classes.  Two techniques are used:
# interfaces and dependency injection (see DI section above)
# events (see EVENT SYSTEM section below)

== Event system ==

NetLogo has its own event system, which is totally separate from the
AWT event system.  It serves a different purpose than AWT events:
NetLogo events are used so that different GUI components can
communicate with each other, and with the execution engine, without
needing to know about each other's method names, implementation
details, or even existence.

Most events are in org.nlogo.window.Events; a few are in org.nlogo.app.Events.
All are subclasses of org.nlogo.window.Event.  They each have an inner "Handler"
interface, which a class must implement in order to be allowed to
handle that event.  Both Events classes are autogenerated from
autogen/events.txt. The structure of events is simple and uniform.

Events should *always* be raised *only* on the AWT event thread.  To
assist with this, a raiseLater() method exists which is based on
invokeLater() in java.awt.EventQueue (and javax.swing.SwingUtilities).

Once raised, a NetLogo event is handled immediately, synchronously,
and in the same thread (the event thread) from which it was raised --
they do not queue up.  Thus when code raises a NetLogo event, control
flow does not return to that code until all event handlers for that
event have run. If you want an event to be handled later instead,
use raiseLater().

If there are multiple handlers for a single event, the handlers run in
no particular order.  (Come to think of it, I don't even know if it's
the same from run to run...  Probably it is...)

Events normally find their handlers through the AWT containment
hierarchy.  In order to raise an event, ordinarily you must be a
component in the same Window, or in a Window with an ancestor in the
same Window, as the object you expect to handle it.  It is possible to
evade this system though and cause events to be passed in a custom
way, even among objects that are not AWT components, using the
EventLinkComponent and EventLinkContainer interfaces.  Using
EventLinkComponent lets an object *raise* events by specifying a "link
parent" through which the events are transmitted.  Conversely,
EventLinkContainer lets events "pass through" an object that
implements to it to its "link children".

Event handlers cannot find out who raised an event.  This helps
enforce that events have clean semantics.

== Threads ==

All NetLogo code runs in the job thread (org.nlogo.job.JobThread).  Never,
never, never run NetLogo code in any other thread.  That includes even
just evaluating reporters, as well as running commands.  Also don't
even access agent data structures (World, Patch, Turtle, AgentSet,
etc.)  from any other thread, since those classes are not threadsafe.
Use JobManager to schedule Logo code for execution that will inspect
or alter the data structures as needed.  Evaluator provides some convenient ways to schedule jobs without having to
interact directly with JobManager.

Code on the AWT event thread must never stop and wait for something to
happen on the job thread.  The job thread often waits on the event
thread, for example when it pauses while the event thread updates the
display, so if the event thread were to ever wait for the job thread,
then deadlock could easily occur.  (Exception: when you use "Halt", or
open a new model, the event thread must wait for the job thread to
shut down all current jobs.  So deadlock can't occur, this is
accomplished by calling interrupt() on the job thread.)

org.nlogo.window.ThreadUtils supplies two convenience methods called waitFor and
waitForResult for use in the perform() methods of gui commands that
let you schedule work on the event thread and make the job thread wait
until that work is finished.

Most other code runs in the event thread.  (There are various places
in NetLogo that locally create other, temporary threads but these 
usages are rare and localized.)

== Strict math ==

To ensure that floating point operations always give the same results,
# never ever use java.lang.Math, always use java.lang.StrictMath instead
# *every* new class and interface you write must be declared "strictfp"

(It's admittedly overkill to follow these rules everywhere, and not just
in the engine code, but it's easier to simply enforce these rules 100%
[using a Scala script I wrote, sign/findbadmath.scala, which detects
violations] than it is to have to decide on a case by case basis whether
it's important to use strict math in that context or not.)

== Collections ==

Don't use java.util.Hashtable, java.util.Vector, or
java.util.Enumeration; they are obsolete.  Use the Java Collections
API instead (http://java.sun.com/docs/books/tutorial/collections/).
(bin/findbadcollections.pl checks this)

== System Dynamics Modeler ==
The System Dynamics Modeler lives in two packages:

`org.nlogo.sdm` holds the classes that represent the system dynamics diagram (Binding, Converter, etc.) and the code that translates the diagram into NetLogo code. 

You'll notice that the class names of diagram elements don't match the names presented to the user. We changed the public names after building the tool. We can't change (at least, it's not trivial to change) the internal names without breaking compatibility with old models (the serialization uses reflection on the class names), so the two are different. 
To translate: 

  ( internal name => public name )
  
  stock => stock
  converter => variable
  flow => rate
  link => binding


`org.nlogo.sdm.gui` holds the GUI for the SDM. The diagram editor is based on JHotDraw, an amazing framework for structured drawing editors. See http://www.jhotdraw.org . `StockFigure` holds the JHotDraw component that represents the `Stock` figure element, etc.

Note that we don't allow classes in org.nlogo.sdm to depend on JHotDraw;
only org.nlogo.sdm.gui is allowed to depend on JHotDraw.  We make
this restriction for several reasons.  One is just to keep things
modular so they are easier to understand and maintain as NetLogo
evolves.  Another, more immediately practical reason is that we want
aggregate models to be able to run headless or as saved applets without
requiring the JHotDraw JAR.

One difficulty with this arises because we want to the classes that
represent the parts of the diagram to implement the
`org.jhotdraw.util.Storable` interface, so that JHotDraw will
take care of serializing and deserializing whole diagrams for us.  (The
serialized form is stored in the .nlogo file.)  The actual classes
themselves, such as Converter and Stock, are in org.nlogo.sdm
though, so they can't implement the interface themselves, since the
interface is part of JHotDraw.  So in the org.nlogo.sdm.gui
package, we define classes called WrappedConverter, WrappedStock, etc.,
that are containers for the original classes and implement the Storable
interface.  These wrapper classes are then used for serialization and
deserialization.

One final note: JHotDraw includes serialization and deserialization
code, but when running headless or in a saved applet, we can't use the
deserialization part because we can't depend on JHotDraw in those
contexts.  So we had to write our own alternate deserialization code
that read the JHotDraw format but ignores the visual information about
the diagram, since it's only important when displaying or editing the
diagram, which you can't do headless or in the applet.  The custom
deserialization code is in org.nlogo.sdm.HeadlessAggregateManager.

== Logging ==
We use log4j for logging.  We never researched using java.util.logging as Reuven requested log4j.
The log package has a compile-time dependency on log4j, but does not have a runtime dependency
on it unless logging is actually enabled.

== Renderer ==
The main rendering class is `org.nlogo.render.AbstractRenderer` it controls the rendering.  There are two subclasses of `AbstractRenderer`, `org.nlogo.hubnet.client.ClientRenderer` and `org.nlogo.render.Renderer`.  As may be obvious from the names `ClientRenderer` is used on HubNet clients and `Renderer` is used in the application (a single renderer object for all views).  The rendering subclasses primarily manage the interaction of the renderer with Agentsets, the order to draw the turtles, and etc.  Neither the `AbstractRenderer` nor any of it's helper renderers can see the agent package, they only deal with "Renderable" objects (`org.nlogo.api.Renderable*').

The AbstractRenderer has several helper renderers, `TopologyRenderer` and the "drawers", turtle, link, trail (drawing), and spotlight.  

'''`TopologyRenderer`''' - Primarily deals with wrapping the graphical elements in the world as necessary and converting NetLogo coordinates to screen coordinates.  There are subclasses for each topology. ''Note: some of the view size information is cached in the topology renderer be careful to update it every time you start rendering a few view or when these values have changed.''  The TopologyRenderer converts NetLogo coordinates to screen coordinates.  Nothing above the TopoR should ever deal with screen coordinates (AbstractRenderer, the drawers) and nothing below should ever deal with NetLogo coordinates (drawables, shape package, etc).  The same goes for sizes, sizes above should be in patches, sizes below should be in pixels. The TopologyRenderer wraps two types of obejcts. `Drawables` are objects that have a draw method and are rendered like an object as opposed to a background.  This includes turtles, links, spotlight, patch highlights.  The second type are backgrounds, essentially, the patches and the drawing.

'''Coordinate Conversions''' - Variables that are NetLogo coordinates should be named `xcor` and `ycor` variables that are screen coordinates should be named `x` and `y`.  The individual topology renderers (box, torus, etc) convert coordinates from NetLogo to screen coordinates.  Everything above the topo renderer should only use NetLogo coordinates and everything below should only use screen coordinates.  At the same time that we convert to screen coordinates we should also convert to pixel sizes instead of patch sizes.



= Testing =

We use JUnit 4 as a framework for including automated tests in our code.  There
is a nice intro to JUnit at http://junit.sourceforge.net/doc/testinfected/testing.htm.
(Though it uses JUnit 3; anyone have a better page to suggest with JUnit 4 examples?)

A few tests use ScalaCheck. ScalaCheck is like QuickCheck in Haskell; it automatically generates
large numbers of random and/or borderline test cases. The ScalaCheck tests are bundled as JUnit
tests so they don't need to be run separately, the JUnit runner runs them.

== Where tests live ==

The org.nlogo.AllTests class lists all of the packages which have tests.
If you add a test to a package that didn't have any before, you must add
it to org.nlogo.AllTests.

The tests run by "make integrate" are in org.nlogo.IntegrationTests.
The idea is that AllTests should be fast, and anything slow should go
in IntegrationTests, to encourage developers to run "make test" very often.
(So "All" is a misnomer, it's only "all" of the fast tests.)

Each package that has any tests in it must have its own AllTests class.
The AllTests class lists of all the test classes in that package.

The tests for a class named Foo should be in a class (in the same package)
called TestFoo, listed in that package's AllTests class.

Inside a test class, each individual test is a public void method with a @Test
annotation. If you need to run the same code before and/or after every test,
use @Before and @After.

Within each test, you use methods like `assertEquals` and
`assertTrue` and so on.  Note that all of this has nothing to do
with Java's built-in assertions mechanism.  (Currently, we make
very little use of Java assertions in NetLogo.) See the JUnit API doc.

== Our tests ==

There are many examples of how to write Test classes in the NetLogo
code base.

Some of our test classes narrowly test the functionality of a particular class.
Such tests are what are most traditionally considered "unit tests".
But we also have tests that test broader swaths of NetLogo functionality.
These are in the org.nlogo.headless package.  For example, TestImportExport
tests import-world and export-world. TestCommands and TestReporters
test the NetLogo language; the Java source for these classes is autogenerated
(by some Python scripts) from autogen/tests/commands/*.txt and
autogen/tests/reporters/*.txt.

== When to add tests ==

Whenever you add a new (non-GUI) primitive to the language, you should add
tests for it to the language tests.

Whenever you add any non-GUI code at all to NetLogo, you should strongly
consider adding tests for that code.  In fact, you may want to intertwine the development
of the code with the development of tests for that code.  This needn't be just an unpleasant
duty -- it can actually make development both faster and more pleasant if you write tests
as you go.  This is known as "test-driven development".

If you are writing GUI code, it is best (if it all possible) to separate the GUI parts of the
code from the underlying logic.  Then you can still write tests for the underlying logic.  For example,
in BehaviorSpace the underlying logic is in the org.nlogo.lab package, and has tests.
The GUI that goes on top of that logic is separate, and lives in the org.nlogo.lab.gui package.
This approach to structuring code has many other benefits besides just facilitating
testing.

== Running tests ==

"make test" runs just the fast unit tests.

"make integrate" runs the fast unit tests plus some integration tests that take longer.

To run a single test class, use "make test1 TEST=<classname>", for example:
  make test1 TEST=headless.TestImportExport
Note you omit the org.nlogo. To run all the tests in
a package, use "make test1 TEST=<packagename>.AllTests", for example:
 make test1 TEST=util.AllTests
Shortcuts exist for TestCommands and TestReporters:
 make tc
 make tr
you can also run just one porition of the command or reporter tests, for example:
 make tc TEST=Ticks
 make tr TEST=Numbers

= Adding primitives =

How to create a Java file describing a primitive for the NetLogo
modeling environment.

== Before you start ==
These instructions are for adding a prim to the core language.
Nearly all new primitives should be in extensions instead, so as not to
clutter the source tree and bloat our jars.

== Basics ==
Adding a new command or reporter to NetLogo is fairly straightforward.
The system has been designed for modular addition of primitives.  Just
drop your prim into the src/org/nlogo/prim/ directory (or
src/org/nlogo/prim/gui/ if it's a primitive that requires the GUI
[applet or application] to be present) and add the prim to
resources/system/tokens.txt.  (Unless it's a secret or internal
primitive, don't forget to add it to the User Manual, too!)

== Creating the File ==

We have adopted certain naming conventions for primitive file names.
* all primitive file names begin with an underscore character "_"
* primitive file names should be only letters and numbers, all lowercase.

Some examples:
* _createturtles.java defines "create-turtles" aka "crt"
* _greaterthan.java defines the ">" operator
* _repeat.java defines "repeat"
* _dump.java defines "__dump"  (double underscores are used for undocumented primitives that either aren't ready to be public yet or are never intended to be public)

The easiest way to make a new primitive is to use an old primitive as
a template.

== Coding Notes ==

NOTE: sorry, this section is out of date [[User:SethTisue|SethTisue]] 15:47, 4 Apr 2008 (CDT)

a prim must be either a command or a reporter -- specify which
by subclassing either Command or Reporter.

the string in the constructor indicates which agent types can
use the primitive -- "OTP" for any, "TP" for turtle or patch,
"T" for just turtle, etc.

implementing the getSyntax() method lets you specify what argument
types your prim takes, and if it's a reporter, what type it
returns

==== commands ====
NOTE: sorry, this section is out of date [[User:SethTisue|SethTisue]] 15:47, 4 Apr 2008 (CDT)

the "false" or "true" in a Command's constructor says
whether the command switches, which is to say, whether control
of execution will switch to the next agent after the command runs.
(The Reporter constructor doesn't take this flag as Reporters
never switch.)

commands that take command blocks use a special form of
the constructor that uses a third argument to specify what kind
of agent will be running the commands in the block (e.g. hatch
and sprout specify it will be turtles)

To define what a Command does, define the perform() method, which 
has a void return type.  The perform() method takes a
Context argument that gives it access to the executing agent, the
stack, etc.  It also has access to the Workspace and World objects
through instance variables in Instruction (which is the common
superclass of Command and Reporter).

for most Commands, the perform() method ends by incrementing the
instruction pointer; some control-flow commands like _if do special
things instead with the instruction pointer

==== reporters ====
NOTE: sorry, this section is out of date [[User:SethTisue|SethTisue]] 15:47, 4 Apr 2008 (CDT)

to define what a Reporter does, define the report() method, which
returns an Object.  The report() method takes a
Context argument that gives it access to the executing agent, the
stack, etc.  It also has access to the Workspace and World objects
through instance variables in Instruction (which is the common
superclass of Command and Reporter).

Reporters should implement the Pure interface if they are either:
* Constant  (e.g. _constinteger, _conststring)
* Constant-preserving (i.e. the result is constant when all of their args are constant.)

The main point here is that this distinction allows us to compute some values at compile-time, rather than run-time.<br/>The result of "Pure" reporters must not depend on the state of the "context", "workspace", or "world".

=== Exceptions ===

NetLogo runtime exceptions are represented by the LogoException class,
and EngineException which is a subclass of LogoException.  LogoException
is a checked exception.

If the user's Logo code tries to do something illegal, it should result in a LogoException
(preferably an EngineException, see below).  Only throw unchecked exceptions
like RuntimeException, IllegalStateException (which is a subclass of RuntimeException)
, etc. in cases where there is a bug in
the Java code.  There shouldn't be any Logo code the user can possibly write that
will produce a RuntimeException.

in the org.nlogo.prim package,
if you want to produce a runtime error with a custom error message,
use: throw new EngineException( this , "message" ) . (EngineException
is a subclass of LogoException.)  It is better to throw an EngineException
than a generic LogoException since the EngineException contains the
instruction where it happened, so the error reporting can pinpoint
the error location more specifically.

if your perform/report method throws a Java exception (other than a
LogoException), it will be caught and handled by NetLogo's runtime
error system -- but you should try to throw a EngineException
(or, if you must, a generic LogoException, but try to use EngineException,
since it has a place to store the Instruction where the error happened)
instead,
since other Java exceptions should never be seen by the user.  A
subclass of EngineException called ArgumentTypeException is also
available, for when you need to manually check the type of your
inputs.

In the org.nlogo.agent.package, you don't have access to EngineException.
A number of methods in org.nlogo.agent use AgentException instead,
a checked exception which is not a LogoException.  How it works is,
the methods in org.nlogo.agent throw AgentException; code in org.nlogo.prim
that invokes those methods should catch AgentException, and, if appropriate,
throw an EngineException instead.

=== Dead turtles ===
The engine already ensures that a dead turtle never executes code, so you
don't need to worry that your new primitive might be run by a dead turtle.

The engine also ensures that when you iterate over an agentset of turtles,
no dead turtles are returned.

You still sometimes need to add checks for whether a turtle is dead, and
that's for primitives that can take a single turtle as input.  Examples include
_turtlevariableof, _follow, _ask, and so on.  Whenever you use reportObject(),
reportAgent(), or reportTurtle(), consider whether you need to add an explicit
check to see if the result is a dead turtle.

= Compiler =

== Packages ==

The compiler is in the org.nlogo.compiler, org.nlogo.generator, and org.nlogo.lex packages.

== Entry points ==

The primary class is Compiler, which implements CompilerInterfae. The main entry points  are compileProgram() and compileMoreCode().
These correspond to two different modes of operation: we're either compiling the entire Procedures tab, or we're compiling an additional snippet of code (e.g. code in a button, or typed into the Command Center) that is interpreted in the context of an already-compiled Procedures tab.

compileProgram() returns a Program object, which may contain multiple Procedure objects.  compileMoreCode() returns a single Procedure object. If the code can't be compiled, a CompilerException is raised.

Some additional entry points support things like syntax highlighting, syntax checking, etc.

== Phases ==

Compilation proceeds in phases. Each phase is implemented by a different class. If you read through Compiler.compile(), you will see each phase in order. The phases are: Tokenizer, StructureParser, IdentifierParser, ExpressionParser, Visitors, Optimizer, TypeParser, ArgumentStuffer, Assembler, Generator.

The phases are described individually below.

== Tokenizer ==

'''''input:''''' ''String containing program text''

'''''output:''''' ''TokenVector containing Token objects''

The entry points are in Tokenizer, which uses the TokenLexer class automatically generated by JFlex from the specification in autogen/TokenLexer.flex.  (Tokenizing is also known as lexing.)

Tokenizing NetLogo isn't very different from tokenizing any other language.  One odd thing we do is distinguish between different kinds of identifiers (command primitives, reporter primitives, built-in variables, etc.) at tokenization time (using a helper class called TokenMapper); you might have expected that would be handled by IdentifierParser.  (I'm not aware of any special reason we do it here instead of there.)

== StructureParser ==
'''''input:''''' ''TokenVector''

'''''output:''''' ''Map containing Procedure objects''

'''''side effects:''''' ''alters Program object; also stores tokens for each Procedure for later retrieval''

StructureParser breaks the code up into declarations and procedures.  The information in the declarations (such as globals, breeds, etc.) causes the Program object to be altered. Each procedure is identified and gets its own TokenVector.

== IdentifierParser ==
'''''input:''''' ''TokenVector for a procedure body, Procedure''

'''''side effects:''''' ''alters TokenVector''

IdentifierParser resolves named references in the program.  For example it connects procedure calls to the Procedure objects they call and connects variable references to the variables they refer to (be they observer, patch, turtle, breed, parameters, locals, or let).

== ExpressionParser ==
'''''input:''''' ''TokenVector for a procedure body''

'''''output:''''' ''parse tree as Statements object''

Converts tokens to parse trees. This is what is usually meant by "parsing". It involves figuring out which reporters are inputs for which other reporters and commands, and interpreting brackets and parentheses, while taking operator precedence into account.

== Visitors ==
'''''input:''''' ''parse tree for a procedure as Statements object''

'''''side effects:''''' ''alters Statements object''

This is actually several classes, each of which could be considered a distinct phase of compilation, but since each class does a very small job, I've lumped them together as a single "phase".

Each visitor implements the AstVisitor interface.  This use of the "Visitor" design pattern makes it very easy to write new classes that do some kind of processing of the parse tree.

At present there are four visitors:
* SetVariableVisitor: make _set calls more specific, e.g. _setobservervariable
* LetToLocalsVisitor: change let variables into Procedure-level local variables (slots in the Activation) where possible
* CarefullyVisitor: connect _errormessage reporters to their enclosing _carefully commands
* TemplateVisitor:  resolve references to template variables to actual slots in the Activation

== Optimizer ==
'''''input:''''' ''parse tree for a procedure as Object[]''

'''''side effects:''''' ''alters parse tree''

Rewrites parts of the parse tree into forms which should run faster.

For example the combination of _any and _with is rewritten to a call to _anywith which exits immediately when an example is found.

Another example is the replacing of "_with(_patches,_equal(_patchvariable:PXCOR,_constinteger:5))" with "_patchcolumn:5".

Each prim, if it is optimizable, knows how to optimize itself, using an optimize0(), optimize1(), or optimize2() method depending on how many inputs it takes.

== TypeParser ==
'''''input:''''' ''iterator over Procedure objects''

'''''side effects:''''' ''alters Procedure objects''

This phase is unique to NetLogo. It involves figuring out what is observer code, what is turtle code, and what is patch code.  Code can be runnable by all three, or just by two, or just by one.  If it isn't runnable by any agent type, a compiler error occurs.

== ArgumentStuffer ==

== Assembler ==
'''''input:''''' ''parse tree for a procedure as Object[]''

'''''output:''''' ''Command[]''

No real action happens in this phase.  Mainly we're just discarding the "scaffolding" of the Object[] arrays, leaving just the Command and Reporter objects themselves.

Exception: optimization of some types of tail recursion happens here, though. (Perhaps that could be reimplemented as a Visitor?)

== Generator ==
'''''input:''''' ''Procedure''

'''''side effects:''''' ''alters Procedure object''

Generator translates NetLogo directly into Java byte code.  It replaces Command and Reporter instances with instances of built-on-the-fly custom subclasses of GeneratedCommand and GeneratedReporter.

see also [[Generator to do]]
