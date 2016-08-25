This is a guide for extension authors about how NetLogo internals will be changing in NetLogo hexy (scheduled to be released as NetLogo 6.0).

## Renames

A number of classes have been renamed. The following is a list of top-level, public classes known to have changed. If your extension depended on inner classes or package-private classes, those will not be listed here.

* `api.CompilerException` -> `core.CompilerException`
* `api.ErrorSource` -> `core.ErrorSource`
* `api.File` -> `core.File`
* `api.FileMode` -> `core.FileMode`
* `api.I18N` -> `core.I18N`
* `api.Instruction` -> `core.Instruction`
* `api.Let` -> `core.Let`
* `api.LogoList` -> `core.LogoList`
* `api.Nobody` -> `core.Nobody`
* `api.PlotPenInterface` -> `core.PlotPenInterface` (some changes)
* `api.Primitive` -> `core.Primitive`
* `api.Program` -> `core.Program`
* `api.Shape` -> `core.Shape`
* `api.ShapeList` -> `core.ShapeList`
* `api.Task` -> `api.AnonymousProcedure`
* `api.CommandTask` -> `api.AnonymousCommand`
* `api.ReporterTask` -> `api.AnonymousReporter`
* `api.Token` -> `core.Token` (several fields renamed as well)
* `api.TokenType` -> `core.TokenType`
* `api.TokenizerInterface` -> `core.TokenizerInterface`
* `api.WorldDimensions` -> `core.WorldDimensions` (now immutable)
* `compiler.Instantiator` -> `core.Instantiator`
* `util.MersenneTwisterFast` -> `api.MersenneTwisterFast`
* `nvm.Workspace.UpdateMode` -> `core.UpdateMode`
* `nvm.Workspace.OutputDestination` -> `api.OutputDestination`
* More renames are likely to be listed in the future...

## Java 8 Changes

### General notes

* Many swing classes are now generic
* `Thread.stop()` now errors

### JOGL and java3D

Java 3D is not supported in Java 8. We upgraded JOGL in the 5.3 series of releases and it is also updated here.
The primary difference is the package formerly known as `javax.media.opengl` is now `com.jogamp.opengl`.
More complex refactors will be needed in some cases involving scala due to the way scala handles static interface members.
Those cases can usually be resolved by changing the name of a class or interface from something like `GL` to something like `GL2` or `GL2ES3`.

## Non-Rename Changes

### Simplification of the `ExtensionManager` API

The following methods have been removed from `api.ExtensionManager`:

* `getExtensionNames` - use `loadedExtensions` instead.
* `getJarPaths` - no longer needed now that applets are dead.
* `getSource` - use `workspace.getSource` instead.
* `getFile` - use `workspace.fileManager.getFile(workspace.attachModelDir)` instead.
* `profilingEnabled` - check if the profiler extension is one of the `loadedExtensions` instead.
* `addToLibraryPath` - avoid using if possible, but if needed use `org.nlogo.api.JavaLibraryPath.setLibraryPath(classManager.getClass, directoryName)`.
* `resolvePath` - use `new java.io.File(workspace.attachModelDir(path))` if needed.
* `resolvePathAsURL` - this was most useful for applets. If you need a file, see `resolvePath` above, otherwise use `workspace.attachModelDir` or `new java.net.URL`.

In addition, `ExtensionManager` has been split into `core.ExtensionManager` and `api.ExtensionManager`.
This split is purely for interface segregation and extension code should continue to use `api.ExtensionManager`.

### Changes to `org.nlogo.api.Program`

The representation of a NetLogo Program has changed dramatically.
The class representing a program is now located in the `org.nlogo.core` package.
Users are advised to consult the source code for a more thorough look at the changes, but the following are some highlights:

* `scala.collection.Seq` is used for list representations instead of `java.util.List`.
* `Program`s now contain a "dialect", a container for miscellaneous information about the environment (3D vs 2D, Desktop vs Web).
* The handling of breeds is quite different. Breeds are now represented as case classes (see `org.nlogo.core.Breed`) which are stored in a map by name.
* `userGlobals` and `interfaceGlobals` are available as separate methods or combined in the `globals` method along with observer variables.
* Since the breeds are no longer `AgentSet`s, `AgentSet`s containing the agents within a breed should be retrieved from the `World`.

### `core.AgentKind` replaces `Agent.class` as way to identify agent type

The following table shows replacements:

| 5.x java | hexy java | 5.x scala | hexy scala |
|----|----|----|----|
| `Class<? extends Agent>` | `org.nlogo.core.AgentKind` | `Class[_ <: Agent]` | `org.nlogo.core.AgentKind` |
| `Patch.class` | `org.nlogo.core.AgentKindJ.Patch()` | `classOf[Patch]` | `org.nlogo.core.AgentKind.Patch` |
| `Turtle.class` | `org.nlogo.core.AgentKindJ.Turtle()` | `classOf[Turtle]` | `org.nlogo.core.AgentKind.Turtle` |
| `Link.class` | `org.nlogo.core.AgentKindJ.Link()` | `classOf[Link]` | `org.nlogo.core.AgentKind.Link` |
| `Observer.class` | `org.nlogo.core.AgentKindJ.Observer()` | `classOf[Observer]` | `org.nlogo.core.AgentKind.Observer` |
| `<agent>.getClass()` | `<agent>.kind()` | `<agent>.getClass` | `<agent>.kind` |
| `<agentset>.type()` | `<agentset>.kind()` | ``<agentset>.`type` `` | `<agentset>.kind` |

Additionally, the following points are worth noticing:

* `AgentSet`s (and their builders) take an `AgentKind`.
* `Agent` has a `kind` method which returns the kind of that agent.

### Changes to `nvm.Procedure`

The following were formerly fields on `nvm.Procedure` and are now methods:

* `topLevel`
* `code`
* `args`
* `fileName` (available as an alias for `filename`)
* `name`
* `displayName`
* `usableBy`
* `localsCount`
* `pos`
* `end`

No longer available:

* `topLevel`

Renamed:

* `taskFormals` -> `lambdaFormals`
* `getTaskFormal` -> `getLambdaFormal`
* `isTask` -> `isLambda`

### Changes to `org.nlogo.api.JobOwner`

* `innerSource(String)` has been changed to `innerSource_=(String)` (scala) and `innerSource_$eq(String)` java

### Renames for task to anonymous procedure

#### Renames in `org.nlogo.api.Argument`

* `getReporterTask` has been renamed to `getReporter`
* `getCommandTask` has been renamed to `getCommand`

#### Renames in `org.nlogo.core.Syntax`

* `Syntax.ReporterTaskType` has been renamed to `Syntax.ReporterType`
* `Syntax.CommandTaskType` has been renamed to `Syntax.CommandType`

### Removal of `DefaultCommand` and `DefaultReporter`

Instead of `org.nlogo.api.DefaultCommand` and `org.nlogo.api.DefaultReporter`, use `org.nlogo.api.Command` and `org.nlogo.api.Reporter`. In addition to renaming the superclass, if your primitive overrides `getAgentClassString` set that in the `Syntax` returned by `getSyntax`. If you use `core.Syntax` in scala, provide [the appropriate named parameter](https://github.com/NetLogo/NetLogo/blob/hexy/parser-core/src/main/core/Syntax.scala#L47) and if you use `core.SyntaxJ` in java, call [any](https://github.com/NetLogo/NetLogo/blob/hexy/parser-core/src/main/core/SyntaxJ.scala#L34) [of](https://github.com/NetLogo/NetLogo/blob/hexy/parser-core/src/main/core/SyntaxJ.scala#L38) [the](https://github.com/NetLogo/NetLogo/blob/hexy/parser-core/src/main/core/SyntaxJ.scala#L62) [methods](https://github.com/NetLogo/NetLogo/blob/hexy/parser-core/src/main/core/SyntaxJ.scala#L75-L76) which take `agentClassString` as a parameter.

### `world` is no longer a field / method on `AgentSet`

When constructing an `AgentSet`, a world is no longer needed.
The `world` method has been removed from `AgentSet`.
A `world` method has been added to `ExtensionContext` for easy access to the `world`.

### Changes to `ExtensionContext`

* A `world` method has been added to `ExtensionContext` for easy access to the `world`.
* The `logCustomMessage` and `logCustomGlobals` methods have been removed from `ExtensionContext`. These can be replaced by calls to the appropriate methods on the workspace.

### Syntax representation

`org.nlogo.core.Syntax` is the type now returned by `org.nlogo.api.Syntax` methods.
`api.Syntax` is retained for ease of use from Java, but `core.Syntax` should be used for all new code written in scala.

### Observer changes

If your code depends on the perspective and/or location of the observer, you should review the changes made to `org.nlogo.api.Observer`.
The primary change is the extraction of orientation into a `scala.Option`.
This has been done to allow headless code to share the API for observer with NetLogo GUI without tracking irrelevant observer location information.

### `api.World` changes

`api.World` has had an interface - `api.WorldRenderable` extracted from it which has various methods on world dealing with rendering updates.
If your use of world depends on any of the methods in `api.WorldRenderable`, you should modify your extension to check that the world you are using implements `WorldRenderable` before performing those operations on it.

### Deprecations

* Extension code which formerly made use of `org.nlogo.util.Femto` should switch to `org.nlogo.core.Femto`. `org.nlogo.util.Femto` is likely to be removed in a future release.

## Added functionality

### Improvements to `api.Context`

`api.Context` now has `world` and `workspace` methods which make it possible to access the current world and workspace without needing to cast the `Context` to an `ExtensionContext`. It is recommended that extensions which *do* cast to an `ExtensionContext` rely on `Context.workspace` and the methods on `api.Workspace` if possible.

### Introduction of `api.Workspace`

`api.Workspace` was introduced in 6.0 and makes available a wealth of functionality which formerly was only available on `nvm.Workspace`. Since it's part of the `api` package, `api.Workspace` should remain binary-compatible for the duration of the 6.0 extensions API.

## Changes to LogoList

`LogoList` was moved from `org.nlogo.api` to `org.nlogo.core`.
`api.LogoList` implemented `java.util.AbstractSequentialList<AnyRef>` while `core.LogoList` does *not* implement it.
It is possible to turn a `LogoList` into an `AbstractSequentialList` by using `toJava` (see table below).
`LogoList` now implements `scala.collection.IndexedSeq[AnyRef]`, giving it access to a number of powerful features accessible from Scala extensions.
 It also had a substantial number of method renames, see the table below:

| 5.x name | hexy name | type |
|----|----|----|
| `iterator` | `javaIterator` | `java.util.Iterator<AnyRef>` |
| `scalaIterator` | `iterator` | `scala.collection.Iterator[AnyRef]` |
| - | `javaIterable`  | `java.lang.Iterable[AnyRef]` |
| - | `apply(i: Int)` | `AnyRef` |
| - | `toJava` | `java.util.AbstractSequentialList<AnyRef>` |