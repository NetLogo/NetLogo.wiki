Before you can use IntelliJ to do NetLogo development, you need to get the command line build going first.  See [[Building]].

## NOTICE

This page is out of date. It refers to Subversion URL's that don't exist anymore now that NetLogo has moved to GitHub. And `.idea/misc.xml` has the same bad URL's. If you are familiar enough with IntelliJ and Git to help bring these instructions and/or `.idea/misc.xml` up-to-date, please do.

## What is IntelliJ IDEA?

IntelliJ IDEA is a free, open-source IDE from JetBrains.  It can be specialized to support any programming language, and has been extensively specialized to support Java development specifically. There is also a fairly mature Scala plugin.

IntelliJ is written in Java and the UI is Swing.

## Supported platforms

In general, IntelliJ runs great on Mac OS X, Windows, and Linux.

Josh and Seth are both on Macs, though, so that's the only platform we've actually tested.  This document is going to assume you're on a Mac running Mac OS X 10.6 or 10.7.

## Recommended version

as of July 21 2009, Josh C is using IntelliJ IDEA Community Edition 9.0.2 Build: 95.66

## Getting started

''NOTE: If the following instructions are unclear, incomplete, or incorrect, please help by improving them!''

Download and install IntelliJ from http://www.jetbrains.org . 

Snow Leopard includes JDK 6, so you're already all set there. Run Software Update if you're not sure you have the latest Java.

### Memory settings

Before launching, you'll want to give IntelliJ more memory. 

If you are on a Mac, you can do this by editing the following file: /Applications/IntelliJ IDEA 9.0.2 CE.app/Contents/Info.plist

Search for the line containing Xms and increase the Xmx from 512m to 1024m:

`-Xmx1024m`

1024m seems like it should probably be enough. The amount of memory on your machine will dictate how much you can give. Feel free to experiment with this setting to increase IntelliJ's performance.

### Launch

Launch IntelliJ. 

### Plugin setup

Before opening the NetLogo project in IntelliJ, you'll want to make sure you have the correct plugins. To Add/Remove/Update plugins, open the Settings Dialog (by clicking on the wrench), then scroll down and click Plugins.

First, and most importantly, you'll want to install the Scala plugin. To add a new plugin, click on the Available tab. Then scroll down to find the plugin that you want (in this case Scala). Click the plugin, then either right click on it to choose Download and Install, or click that little disk with an arrow near the top of the tab.

Don't install the Scala Power Pack plugin, it's old and hasn't been updated in a long time.

There's an SBT plugin, but the last time Josh tried it (circa May 2010), it caused him more problems than it was worth. Maybe it will improve.

Second, you'll want to weed out some plugins that aren't being used, or cause problems. First, remove the JUnit plugin, because that causes some annoying dialogs to pop up for certain ScalaTest tests that are also JUnit tests. Removing it means that you'll only see ScalaTest dialogs, which is what is desired. The only plugins required for NetLogo are Scala and Subversion; all others can be disabled, especially if you know you won't be using them. This should improve the performance of IntelliJ. As with the memory settings, feel free to experiment with the plugins on your machine to determine what works best. 

After changing any plugins, you'll need to relaunch IntelliJ. 

### Source code setup

You have two choices for how you want to work.  You can either have IntelliJ do its own SVN checkout of the netlogo tree, or you can work with an existing SVN checkout.

Option 1: Checkout from IntelliJ

  menu: Version Control -> Checkout from Version Control -> Subversion
  Add a new repository by clicking the + button. This will ask you for a url. 
  Put svn+ssh://monk.ccl.northwestern.edu/srv/svnrepos/netlogo
 
  If all is set up properly you will now be able to browse the SVN repository. 
  Choose what you want to check out (trunk, a branch, or a tag, for examples branches/4.2), click it and click the Checkout button.  
  This will take a few minutes to complete.

Option 2: Use existing checkout

  menu: File -> Open Project...
  In the dialog, navigate to the base directory of your netlogo checkout. You should see it appear with an IntelliJ icon. 
  This means that IntelliJ understands that it is an IntelliJ project. Click it, and click OK.

### Project JDK setup

Finally, you might have to set the JDK for the project. 

   menu: Project Structure (also that book and tetris looking thingy to the right of the wrench)
   click project, and then set the project SDK. You might have to add a new JDK if one isn't automatically detected.
   click New -> JSDK, then navigate to a JDK directory and choose it.

Note that on Snow Leopard, the only actual Java/JDK that exists is 1.6.  The directories for 1.4, 1.5, etc are all fakes.

## Running and debugging

### Building

To Build the code, click Menu -> Build -> Make Project, or control-F9.  The first time you build, it should take a few minutes, because IntelliJ has to build all of the code. But, successive runs it only needs to build what has been modified. Running code and tests automatically builds the code before the run, so it isn't necessary to build the code. However, it is helpful when you just want to see compilation errors.  

### Running

To Run, near the top, next to the green play button is a drop down menu. Make sure App is selected, and then click the green play button. This will first build the code (see above), then will launch netlogo with the freshly compiled classes.

### Debugging

To Debug, do exactly the same as above, but instead of clicking the green play button, click the button immediately to the left of it. It has a bug on it. 

### Running tests

To Run a test, right click on the class and click Run "Classname", or click the test and type Control-Shift-F10. Simple as that.

### Debugging tests

To Debug a test, right click on the class and click Debug "Classname", or click the test and type Control-Shift-F9. Simple as that.

## Git

Coming soon!

## Final tips

### Auto completion

For auto completion, use control-space. For example, type in: 

"hello, world!".

Then after the . type control-space. This will bring up a dialog of all the possible methods on String. You can navigate it using the arrow keys, or the mouse. 

This also works without the dot. Example:

"hello, world!" 

Then typing control-space after the . will bring up the same dialog.  

### Code navigation

You can use command-click on vals, vars, classes, packages (pretty much anything), to bring you directly to the declaration of whatever it is your clicking on. 

### Auto import

When you type in a class that isn't imported, IntelliJ will show it in red.  Typing Alt-Enter will bring up a dialog that shows a list of the classes that you could possibly import.  For example, if you type "def x:Connection", Connection might come up in red. Pressing Alt-Enter would bring up a dialog with:

 * java.sql.Connection
 * org.example.Connection
 * com.something.else.Connection

You can then choose the class that you intended and IntelliJ will add an import statement automatically.

## Troubleshooting

I (Sergey) ran into some problems compiling NetLogo using IntelliJ 10.5.1 with scala plugin 0.4.1205.  Since I ran into some of these repeatedly and on multiple OSs, I decided to document the problems and the workarounds I found.

This section was written July 2011.

### Compiler Internal Error

'''Problem:'''

Immediately after hitting compile, you get the error:

`Compiler internal error. Process terminated with exit code 1`

No further information is given.

'''Suspected cause:'''

I believe now the error may be due to the "-g" option given to scalac, but I can't be sure because Workaround !#2 is what I initially used.

'''Workaround:'''

Try going to Project Structure -> Facets -> Scala -> Scala (NetLogo) and delete "-g" from the "Additional  command-line parameters" field.  Leave the rest.  Then hit OK and try compiling again.  If it doesn't work, read on about using fsc.

'''Workaround !#2:'''

Use the fast Scala compiler:

 * Go to Settings -> Compiler -> Scala Compiler and check "Use fsc (fast scalac)".
 * Then go to Project Structure -> Facets -> Scala -> Scala (NetLogo) and delete everything inside the "Additional command-line parameters" field.
   * For reference, this field used to contain: `-g -unchecked -Xfatal-warnings -encoding us-ascii -Xcheckinit -deprecation`
   * Deleting this technically shouldn't be necessary, but sometimes fsc apparently interprets the first option, "-g", as if it's a source file, so it will complain that it can't find the file "-g".

== scalac internal error ==

'''Problem:'''

The following error occurs when trying to compile NetLogo:

{{{
Scalac internal error: class java.lang.reflect.InvocationTargetException [sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method),
sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39),
sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25),
java.lang.reflect.Method.invoke(Method.java:597),
org.jetbrains.plugins.scala.compiler.rt.FastScalacRunner.main(FastScalacRunner.java:66)][java.lang.ProcessBuilder.start(ProcessBuilder.java:460),
scala.sys.process.ProcessBuilderImpl$Simple.run(ProcessBuilderImpl.scala:68),
scala.sys.process.ProcessBuilderImpl$DaemonBuilder.run(ProcessBuilderImpl.scala:22),
scala.sys.process.ProcessBuilderImpl$AbstractBuilder.run(ProcessBuilderImpl.scala:97),
scala.sys.process.ProcessBuilderImpl$AbstractBuilder.run(ProcessBuilderImpl.scala:96),
scala.tools.nsc.CompileSocket.startNewServer(CompileSocket.scala:101),
scala.tools.nsc.CompileSocket.getPort(CompileSocket.scala:127),
scala.tools.nsc.CompileSocket.getsock$1(CompileSocket.scala:166),
scala.tools.nsc.CompileSocket.getOrCreateSocket(CompileSocket.scala:184),
scala.tools.nsc.StandardCompileClient.process(CompileClient.scala:46),
scala.tools.nsc.CompileClient.process(CompileClient.scala),
sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method),
sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39), 
sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25),
java.lang.reflect.Method.invoke(Method.java:597),
org.jetbrains.plugins.scala.compiler.rt.FastScalacRunner.main(FastScalacRunner.java:66)]sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39)
sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25)
java.lang.reflect.Method.invoke(Method.java:597)
org.jetbrains.plugins.scala.compiler.rt.FastScalacRunner.main(FastScalacRunner.java:66)
Caused by java.io.IOException: Cannot run program "scala": java.io.IOException: error=2, No such file or directory
java.lang.ProcessBuilder.start(ProcessBuilder.java:460)
scala.sys.process.ProcessBuilderImpl$Simple.run(ProcessBuilderImpl.scala:68)
scala.sys.process.ProcessBuilderImpl$DaemonBuilder.run(ProcessBuilderImpl.scala:22)
scala.sys.process.ProcessBuilderImpl$AbstractBuilder.run(ProcessBuilderImpl.scala:97)
scala.sys.process.ProcessBuilderImpl$AbstractBuilder.run(ProcessBuilderImpl.scala:96)
scala.tools.nsc.CompileSocket.startNewServer(CompileSocket.scala:101)
scala.tools.nsc.CompileSocket.getPort(CompileSocket.scala:127)
scala.tools.nsc.CompileSocket.getsock$1(CompileSocket.scala:166)
scala.tools.nsc.CompileSocket.getOrCreateSocket(CompileSocket.scala:184)
scala.tools.nsc.StandardCompileClient.process(CompileClient.scala:46)
scala.tools.nsc.CompileClient.process(CompileClient.scala)
sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39)
sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25)
java.lang.reflect.Method.invoke(Method.java:597)
org.jetbrains.plugins.scala.compiler.rt.FastScalacRunner.main(FastScalacRunner.java:66)
Caused by java.io.IOException: java.io.IOException: error=2, No such file or directory
java.lang.UNIXProcess.<init>(UNIXProcess.java:148)
java.lang.ProcessImpl.start(ProcessImpl.java:65)
java.lang.ProcessBuilder.start(ProcessBuilder.java:453)
scala.sys.process.ProcessBuilderImpl$Simple.run(ProcessBuilderImpl.scala:68)
scala.sys.process.ProcessBuilderImpl$DaemonBuilder.run(ProcessBuilderImpl.scala:22)
scala.sys.process.ProcessBuilderImpl$AbstractBuilder.run(ProcessBuilderImpl.scala:97)
scala.sys.process.ProcessBuilderImpl$AbstractBuilder.run(ProcessBuilderImpl.scala:96)
scala.tools.nsc.CompileSocket.startNewServer(CompileSocket.scala:101)
scala.tools.nsc.CompileSocket.getPort(CompileSocket.scala:127)
scala.tools.nsc.CompileSocket.getsock$1(CompileSocket.scala:166)
scala.tools.nsc.CompileSocket.getOrCreateSocket(CompileSocket.scala:184)
scala.tools.nsc.StandardCompileClient.process(CompileClient.scala:46)
scala.tools.nsc.CompileClient.process(CompileClient.scala)
sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39)
sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25)
java.lang.reflect.Method.invoke(Method.java:597)
org.jetbrains.plugins.scala.compiler.rt.FastScalacRunner.main(FastScalacRunner.java:66)
}}}

'''Suspected cause:'''

The key line in the error is this one:

`Caused by java.io.IOException: Cannot run program "scala": java.io.IOException: error=2, No such file or directory`

Apparently fsc requires Scala to be installed on the system.  (However, I tried compiling a Hello World program in Scala using IntelliJ and fsc and it worked fine, so I'm not certain this is the case.  But it is apparent from the error that something is trying to call "scala").

'''Workaround:'''

Modify $PATH to include the scala installation directory.

== Errors in SampleScalaExtension.scala ==

'''Problem:'''

Any compilation errors in SampleScalaExtension.scala.

'''Workaround:'''

Right click on the "extensions" directory in the Project pane and select Mark Directory As -> Excluded.  Use sbt to build extensions.

== Errors in RunsPanel.scala ==

'''Problem:'''

Any compilation errors in RunsPanel.scala.

'''Workaround:'''

Right click on the "plugins" directory in the Project pane and select Mark Directory As -> Excluded.  Use sbt to build plugins.

== Errors in XMLLayout.scala ==

'''Problem:'''

When compiling NetLogo, you get these errors in src/main/org/nlogo/log/XMLLayout.scala:

{{{
Line 27:
error: value getLoggerName is not a member of org.apache.log4j.spi.LoggingEvent
val loggerName = event.getLoggerName

Line 30:
error: value getLevel is not a member of org.apache.log4j.spi.LoggingEvent
attributes.addAttribute("", "", "level", "CDATA", event.getLevel.toString)
}}}

'''Cause:'''

I have no idea what causes these errors. This is almost certainly a compiler bug because you can navigate to those definitions just fine, and they come up in the auto-completion lists.  Those functions are clearly defined.  Adding empy parens after the invocation doesn't get rid of the error either.

'''Workaround:'''

Just comment out those lines and hope nothing breaks. (Please update this section if you are aware of a better solution).

== TokenLexer.java ==

'''Problem:'''

Got this set of errors when trying to compile on Windows. NOT using fsc, using the regular scala compiler, but without the "-g" option:

{{{
src\main\org\nlogo\lex\TokenLexer.java    Error:Error:line (240)cannot find symbol variable LITERAL
    Error:line (249)cannot find symbol variable KEYWORD
    Error:line (257)cannot find symbol variable COMMAND
    Error:line (267)cannot find symbol variable REPORTER
    Error:line (274)cannot find symbol variable VARIABLE
    Error:line (279)cannot find symbol variable CONSTANT
    Error:line (284)cannot find symbol variable IDENT
    Error:line (754)cannot find symbol variable BAD
    Error:line (760)cannot find symbol variable COMMENT
    Error:line (786)cannot find symbol variable CONSTANT
    Error:line (791)cannot find symbol variable COMMA
    Error:line (795)cannot find symbol variable OPEN_BRACE
    Error:line (803)cannot find symbol variable CLOSE_BRACKET
    Error:line (807)cannot find symbol variable OPEN_BRACKET
    Error:line (817)cannot find symbol variable BAD
    Error:line (826)cannot find symbol variable CONSTANT
    Error:line (832)cannot find symbol variable BAD
    Error:line (840)cannot find symbol variable COMMAND
    Error:line (846)cannot find symbol variable CLOSE_BRACE
    Error:line (851)cannot find symbol variable BAD
    Error:line (864)cannot find symbol class Number
    Error:line (866)cannot find symbol variable BAD
    Error:line (866)cannot find symbol variable CONSTANT
    Error:line (875)cannot find symbol variable OPEN_PAREN
    Error:line (883)cannot find symbol variable CLOSE_PAREN
    Error:line (892)cannot find symbol variable BAD
}}}

Note that this file is not under version control.

'''Suspected  cause:'''

In TokenType.scala, there's an abstract sealed trait TokenType, and an object TokenType which contains a bunch of case classes derived from TokenType.  I guess this is legal, although the self-referential nature of this definition seems a bit weird to me.  I think the Scala compiler was supposed to emit a TokenType class that contains all the members of the TokenType object, including LITERAL, KEYWORD, and so on.  But when I looked at the compiled class files, I saw that it actually emitted a bunch of classes of the form TokenType$LITERAL$.class, TokenType$KEYWORD$.class, and so on.  Using these names instead of TokenType.KEYWORD, and appending them with .MODULE$, made the compiler see them again.

'''Workaround:'''

First import org.nlogo.api.* at the top of TokenLexer.java. Then replace all occurrences of TokenType.SOMETHING with TokenType$SOMETHING$.MODULE$ in that file.

If you can search and replace via regex, then the following trick will do it:

'''Find:''' `TokenType\.([\w]+)`  
'''Replace with:''' `TokenType$\1$\.MODULE$`

This resulted in some additional errors:

For this line:

`scala.Either<String, Double> result = org.nlogo.api.Number.parse( text ) ;`

I got the error: `cannot find symbol class Number`

I didn't see a Number class in org.nlogo.api, but I saw a NumberParser class.  I think this was the intended one, so just change the line to:

`scala.Either<String, Double> result = org.nlogo.api.NumberParser.parse( text ) ;`

== AutoConverter1Tests.scala ==

'''Problem:'''

You get the following errors in AutoConverter1Tests.scala when compiling NetLogo in IntelliJ with fsc, the fast scala compiler:

{{{
src\test\org\nlogo\compiler\AutoConverter1Tests.scala    Error:Error:line (15)error: not found: type AutoConverter1
new AutoConverter1()(Compiler.Tokenizer2D)
    Error:Error:line (71)error: not found: value AutoConverter1
test2DAnd3d("4.2pre4", "to setup clear-all end", "to setup " + AutoConverter1.clearAllAndResetTicks + " end")
    Error:Error:line (72)error: not found: value AutoConverter1
test2DAnd3d("4.2pre4", "to setup ca end", "to setup " + AutoConverter1.clearAllAndResetTicks + " end")
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\AutoConverter2Tests.scala
    Error:Error:line (5)error: Version is not a member of org.nlogo.api
import org.nlogo.api.Version
    Error:Error:line (12)error: not found: type AutoConverter2
val converter = new AutoConverter2(workspace, false)(Compiler.Tokenizer2D)
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\nvm\DummyWorkspace.scala
    Error:Error:line (5)error: WorldDimensions is not a member of org.nlogo.api
import org.nlogo.api.{WorldDimensions, DummyCompilerServices, DummyExtensionManager, ExtensionManager,
    Error:Error:line (9)error: not found: type DummyCompilerServices
class DummyWorkspace extends DummyCompilerServices with Workspace {
C:\Users\serg\Dropbox\NetLogo\src\main\org\nlogo\nvm\Workspace.java
    Error:Error:line (12)error: ImporterUser is not a member of _root_.org.nlogo.api
import org.nlogo.api.ImporterUser;
    Error:Error:line (18)error: not found: type ImporterUser
extends ImporterUser, JobManagerOwner, CompilerServices, RandomServices {
    Error:Error:line (8)error: CompilerServices is not a member of _root_.org.nlogo.api
import org.nlogo.api.CompilerServices;
    Error:Error:line (18)error: not found: type CompilerServices
extends ImporterUser, JobManagerOwner, CompilerServices, RandomServices {
    Error:Error:line (9)error: RandomServices is not a member of _root_.org.nlogo.api
import org.nlogo.api.RandomServices;
    Error:Error:line (18)error: not found: type RandomServices
extends ImporterUser, JobManagerOwner, CompilerServices, RandomServices {
C:\Users\serg\Dropbox\NetLogo\src\main\org\nlogo\agent\World.java
    Error:Error:line (34)error: not found: type org
implements org.nlogo.api.World {
    Error:Error:line (16)error: Program is not a member of _root_.org.nlogo.api
import org.nlogo.api.Program;
    Error:Error:line (1,262)error: not found: type Program
public void program(Program program) {
    Error:Error:line (1,258)error: not found: type Program
public Program program() {
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\BreedIdentifierHandlerTests.scala
    Error:Error:line (4)error: Program is not a member of org.nlogo.api
import org.nlogo.api.{ Program, Token, TokenType, Version }
    Error:Error:line (8)error: not found: type Token
def tester(handler: BreedIdentifierHandler.Helper, code: String, tokenString: String): Token = {
    Error:Error:line (8)error: not found: value BreedIdentifierHandler
def tester(handler: BreedIdentifierHandler.Helper, code: String, tokenString: String): Token = {
    Error:Error:line (9)error: not found: type Program
val program = new Program(false)
    Error:Error:line (22)error: not found: value BreedIdentifierHandler
val token = tester(BreedIdentifierHandler.turtle("CREATE-*", TokenType.COMMAND, false,
    Error:Error:line (29)error: not found: value BreedIdentifierHandler
val token = tester(BreedIdentifierHandler.directedLink
    Error:Error:line (38)error: not found: value BreedIdentifierHandler
val token = tester(BreedIdentifierHandler.directedLink
    Error:Error:line (47)error: not found: value BreedIdentifierHandler
val token = tester(BreedIdentifierHandler.undirectedLink
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\ConstantFolderTests.scala
    Error:Error:line (4)error: CompilerException is not a member of org.nlogo.api
import org.nlogo.api.{ CompilerException, DummyExtensionManager, Program }
    Error:Error:line (10)error: value Tokenizer2D is not a member of object java.lang.Compiler
implicit val tokenizer = Compiler.Tokenizer2D
    Error:Error:line (11)error: not found: type Program
val program = new Program(false)
    Error:Error:line (12)error: not found: type StructureParser
val results = new StructureParser(
    Error:Error:line (19)error: not found: type IdentifierParser
new IdentifierParser(program, java.util.Collections.emptyMap[String, Procedure],
    Error:Error:line (22)error: not found: type ExpressionParser
val procdef = new ExpressionParser(procedure).parse(tokens).head
    Error:Error:line (48)error: not found: type CompilerException
intercept[CompilerException] {
C:\Users\serg\Dropbox\NetLogo\src\tools\org\nlogo\tools\InterfaceComponentTester.scala
    Error:Error:line (4)error: NetLogoListener is not a member of org.nlogo.api
import org.nlogo.api.{ NetLogoListener, CompilerException , StringUtils }
    Error:Error:line (5)error: InterfaceComponent is not a member of org.nlogo.lite
import org.nlogo.lite.InterfaceComponent
    Error:Error:line (6)error: SysInfo is not a member of org.nlogo.util
import org.nlogo.util.SysInfo
    Error:Error:line (8)error: UserCancelException is not a member of awt
import awt.UserCancelException
    Error:Error:line (25)error: not found: type InterfaceComponent
val comp = new InterfaceComponent(frame)
    Error:Error:line (100)error: not found: type UserCancelException
ignoring(classOf[UserCancelException]) {
    Error:Error:line (147)error: not found: type UserCancelException
ignoring(classOf[UserCancelException]) {
    Error:Error:line (84)error: not found: value SysInfo
println(SysInfo.getMemoryInfoString)
    Error:Error:line (193)error: not found: type NetLogoListener
class NoisyListener extends NetLogoListener {
    Error:Error:line (200)error: not found: value StringUtils
else truncate(StringUtils.escapeString(x.toString)))
    Error:Error:line (218)error: not found: type CompilerException
override def commandEntered(owner: String, text: String, agentType: Char, errorMsg: CompilerException) =
    Error:Error:line (220)error: not found: type CompilerException
override def codeTabCompiled(text: String, errorMsg: CompilerException) =
C:\Users\serg\Dropbox\NetLogo\src\tools\org\nlogo\tools\LocalizationReport.scala
    Error:Error:line (2)error: I18N is not a member of org.nlogo.api
import org.nlogo.api.I18N
    Error:Error:line (3)error: object I18N is not a member of package org.nlogo.api
import org.nlogo.api.I18N.BundleKind
    Error:Error:line (39)error: not found: value I18N
val guiKeysAndArgsAndExpectations = BundleAndKeysAndArgsAndExpectations(I18N.gui, List(
    Error:Error:line (53)error: not found: value I18N
val errorKeysAndArgsAndExpectations = BundleAndKeysAndArgsAndExpectations(I18N.errors, List(
    Error:Error:line (255)error: constructor cannot be instantiated to expected type;
found   : Good
required: Missing
case Good(t) => if (expectedEnglishResult.isDefined && t != expectedEnglishResult.get) Wrong(t) else e
    Error:Error:line (255)error: not found: value t
case Good(t) => if (expectedEnglishResult.isDefined && t != expectedEnglishResult.get) Wrong(t) else e
    Error:Error:line (255)error: not found: value t
case Good(t) => if (expectedEnglishResult.isDefined && t != expectedEnglishResult.get) Wrong(t) else e
    Error:Error:line (269)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
val keysGood = resultsForEachTestKey.collect{ case g@(_, Good(_), Good(_)) => g }
    Error:Error:line (272)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
case ex@(_, Exploded(e), _) => ex
    Error:Error:line (273)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
case ex@(_, _, Exploded(e)) => ex
    Error:Error:line (280)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
case w@(_, Wrong(t), _) => w
    Error:Error:line (281)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
case w@(_, _, Wrong(t)) => w
    Error:Error:line (287)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
case m@(_, Missing(_), _) => m
    Error:Error:line (288)error: constructor cannot be instantiated to expected type;
found   : (T1, T2, T3)
required: Nothing
case m@(_, _, Missing(_)) => m
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\TypeParserTests.scala
    Error:Error:line (4)error: CompilerException is not a member of org.nlogo.api
import org.nlogo.api.{ CompilerException, DummyExtensionManager, Program }
    Error:Error:line (10)error: not found: type ProcedureDefinition
private def compile(source: String, is3D: Boolean): Seq[ProcedureDefinition] = {
    Error:Error:line (11)error: value Tokenizer3D is not a member of object java.lang.Compiler
implicit val tokenizer = if (is3D) Compiler.Tokenizer3D else Compiler.Tokenizer2D
    Error:Error:line (11)error: value Tokenizer2D is not a member of object java.lang.Compiler
implicit val tokenizer = if (is3D) Compiler.Tokenizer3D else Compiler.Tokenizer2D
    Error:Error:line (12)error: not found: type Program
val program = new Program(is3D)
    Error:Error:line (13)error: not found: type StructureParser
val results = new StructureParser(tokenizer.tokenize(source), None, program,
    Error:Error:line (17)error: not found: type ProcedureDefinition
val defs = new collection.mutable.ArrayBuffer[ProcedureDefinition]
    Error:Error:line (26)error: not found: type TypeParser
new TypeParser(defs).parse()
    Error:Error:line (37)error: not found: type ProcedureDefinition
defs.map { pd: ProcedureDefinition => pd.procedure.name + ":" + pd.procedure.usableBy }
    Error:Error:line (45)error: not found: type CompilerException
val e = intercept[CompilerException] {
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\generator\MethodSelectorTests.scala
    Error:Error:line (9)error: not found: value MethodSelector
import MethodSelector._
C:\Users\serg\Dropbox\NetLogo\src\main\org\nlogo\nvm\Instruction.java
    Error:Error:line (18)error: not found: type org
implements org.nlogo.api.TokenHolder {
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\TestAllSyntaxes.scala
    Error:Error:line (22)error: value TokenMapper2D is not a member of object java.lang.Compiler
val c = Compiler.TokenMapper2D.allCommandClassNames
    Error:Error:line (23)error: value TokenMapper2D is not a member of object java.lang.Compiler
val r = Compiler.TokenMapper2D.allReporterClassNames
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\StructureParserTests.scala
    Error:Error:line (5)error: CompilerException is not a member of org.nlogo.api
import org.nlogo.api.{ CompilerException, DummyExtensionManager, Program, Token }
    Error:Error:line (10)error: not found: value StructureParser
private def compile(source: String, program: Program): StructureParser.Results = {
    Error:Error:line (10)error: not found: type Program
private def compile(source: String, program: Program): StructureParser.Results = {
    Error:Error:line (11)error: value Tokenizer2D is not a member of object java.lang.Compiler
implicit val tokenizer = Compiler.Tokenizer2D
    Error:Error:line (12)error: not found: type StructureParser
new StructureParser(tokenizer.tokenize(source), None, program,
    Error:Error:line (17)error: not found: type Program
val program = new Program(false)
    Error:Error:line (32)error: not found: type CompilerException
intercept[CompilerException] {
    Error:Error:line (35)error: not found: type CompilerException
intercept[CompilerException] {
    Error:Error:line (40)error: not found: type Program
val results = compile("to go fd 1 end", new Program(false))
    Error:Error:line (45)error: not found: type Program
val program = new Program(false)
    Error:Error:line (59)error: not found: type Program
val program = new Program(false)
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\TestSourcePositions.scala
    Error:Error:line (4)error: DummyExtensionManager is not a member of org.nlogo.api
import org.nlogo.api.{ DummyExtensionManager, Program, Version }
    Error:Error:line (6)error: not found: object Version
import Version.useGenerator
    Error:Error:line (9)error: not found: type Program
val program = new Program(false)
    Error:Error:line (11)error: value compileMoreCode is not a member of object java.lang.Compiler
Compiler.compileMoreCode("to foo __ignore " + source + "\nend", None, program,
    Error:Error:line (15)error: value compileMoreCode is not a member of object java.lang.Compiler
Compiler.compileMoreCode("to foo " + source + "\nend", None, program,
C:\Users\serg\Dropbox\NetLogo\src\test\org\nlogo\compiler\TestGenerator.scala
    Error:Error:line (4)error: DummyExtensionManager is not a member of org.nlogo.api
import org.nlogo.api.{ DummyExtensionManager, Program, Version }
    Error:Error:line (11)error: not found: type Program
new Program(List("glob1").asJava, false)
    Error:Error:line (16)error: value compileMoreCode is not a member of object java.lang.Compiler
Compiler.compileMoreCode(
    Error:Error:line (27)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (42)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (51)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (60)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (66)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (72)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (78)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (85)error: not found: value Version
if(Version.useGenerator)
    Error:Error:line (96)error: not found: value Version
if(Version.useGenerator)
}}}

'''Workaround:'''

I'm not sure what the cause is, but the errors go away when you switch to the regular Scala compiler:

Go to Settings -> Compiler -> Scala Compiler and uncheck "Use fsc (fast scalac)".

== Coding error, bad translation key (runtime error) ==

'''Problem:'''

You get this runtime error when opening a model in NetLogo:

{{{
NetLogo is unable to supply you with more details about this error.  Please report the problem to bugs@ccl.northwestern.edu and paste the contents of this window into your E-mail.

java.lang.RuntimeException: coding error, bad translation key: compiler.SetVisitor.notSettable for Errors
 at scala.sys.package$.error(package.scala:27)
 at org.nlogo.api.I18N$BundleKind$$anonfun$2$$anonfun$apply$2.apply(I18N.scala:65)
 at org.nlogo.api.I18N$BundleKind$$anonfun$2$$anonfun$apply$2.apply(I18N.scala:65)
 at scala.Option.getOrElse(Option.scala:109)
 at org.nlogo.api.I18N$BundleKind$$anonfun$2.apply(I18N.scala:65)
 at org.nlogo.api.I18N$BundleKind$$anonfun$2.apply(I18N.scala:62)
 at scala.Option.getOrElse(Option.scala:109)
 at org.nlogo.api.I18N$BundleKind.getN(I18N.scala:62)
 at org.nlogo.api.I18N$BundleKind.get(I18N.scala:58)
 at org.nlogo.compiler.SetVisitor.<init>(SetVisitor.scala:16)
 at org.nlogo.compiler.CompilerMain$$anonfun$compile$2.apply(CompilerMain.scala:43)
 at org.nlogo.compiler.CompilerMain$$anonfun$compile$2.apply(CompilerMain.scala:37)
 at scala.collection.mutable.ResizableArray$class.foreach(ResizableArray.scala:60)
 at scala.collection.mutable.ArrayBuffer.foreach(ArrayBuffer.scala:44)
 at org.nlogo.compiler.CompilerMain$.compile(CompilerMain.scala:37)
 at org.nlogo.compiler.Compiler$.compileMoreCode(Compiler.scala:33)
 at org.nlogo.window.CompilerManager.handle(CompilerManager.java:233)
 at org.nlogo.window.Events$CompileMoreSourceEvent.beHandledBy(Events.java:191)
 at org.nlogo.window.Event.doRaise(Event.java:196)
 at org.nlogo.window.Event.raise(Event.java:120)
 at org.nlogo.window.JobWidget.source(JobWidget.java:155)
 at org.nlogo.app.CommandLine.executeCurrentBuffer(CommandLine.java:168)
 at org.nlogo.app.CommandLine.keyPressed(CommandLine.java:126)
 at java.awt.Component.processKeyEvent(Component.java:6246)
 at javax.swing.JComponent.processKeyEvent(JComponent.java:2801)
 at java.awt.Component.processEvent(Component.java:6065)
 at java.awt.Container.processEvent(Container.java:2041)
 at java.awt.Component.dispatchEventImpl(Component.java:4651)
 at java.awt.Container.dispatchEventImpl(Container.java:2099)
 at java.awt.Component.dispatchEvent(Component.java:4481)
 at java.awt.KeyboardFocusManager.redispatchEvent(KeyboardFocusManager.java:1850)
 at java.awt.DefaultKeyboardFocusManager.dispatchKeyEvent(DefaultKeyboardFocusManager.java:712)
 at java.awt.DefaultKeyboardFocusManager.preDispatchKeyEvent(DefaultKeyboardFocusManager.java:990)
 at java.awt.DefaultKeyboardFocusManager.typeAheadAssertions(DefaultKeyboardFocusManager.java:855)
 at java.awt.DefaultKeyboardFocusManager.dispatchEvent(DefaultKeyboardFocusManager.java:676)
 at java.awt.Component.dispatchEventImpl(Component.java:4523)
 at java.awt.Container.dispatchEventImpl(Container.java:2099)
 at java.awt.Window.dispatchEventImpl(Window.java:2478)
 at java.awt.Component.dispatchEvent(Component.java:4481)
 at java.awt.EventQueue.dispatchEventImpl(EventQueue.java:643)
 at java.awt.EventQueue.access$000(EventQueue.java:84)
 at java.awt.EventQueue$1.run(EventQueue.java:602)
 at java.awt.EventQueue$1.run(EventQueue.java:600)
 at java.security.AccessController.doPrivileged(Native Method)
 at java.security.AccessControlContext$1.doIntersectionPrivilege(AccessControlContext.java:87)
 at java.security.AccessControlContext$1.doIntersectionPrivilege(AccessControlContext.java:98)
 at java.awt.EventQueue$2.run(EventQueue.java:616)
 at java.awt.EventQueue$2.run(EventQueue.java:614)
 at java.security.AccessController.doPrivileged(Native Method)
 at java.security.AccessControlContext$1.doIntersectionPrivilege(AccessControlContext.java:87)
 at java.awt.EventQueue.dispatchEvent(EventQueue.java:613)
 at java.awt.EventDispatchThread.pumpOneEventForFilters(EventDispatchThread.java:269)
 at java.awt.EventDispatchThread.pumpEventsForFilter(EventDispatchThread.java:184)
 at java.awt.EventDispatchThread.pumpEventsForHierarchy(EventDispatchThread.java:174)
 at java.awt.EventDispatchThread.pumpEvents(EventDispatchThread.java:169)
 at java.awt.EventDispatchThread.pumpEvents(EventDispatchThread.java:161)
 at java.awt.EventDispatchThread.run(EventDispatchThread.java:122)
}}}

'''Suspected cause:'''

The files used for internatiolization are out of date because you haven't built using sbt in a while.  When building with sbt, the following files (which are under version control):

 * dist/i18n/Errors_en.txt
 * dist/i18n/Errors_es.txt
 * dist/i18n/GUI_Strings_en.txt
 * dist/i18n/GUI_Strings_es.txt

Get copied into here (where they are not under version control):
 * resources/Errors_en.properties
 * resources/Errors_es.properties
 * resources/GUI_Strings_en.properties
 * resources/GUI_Strings_es.properties

'''Workaround:'''

If any of the files in dist/i18n are updated, you will need to manually copy them into the resources directory.