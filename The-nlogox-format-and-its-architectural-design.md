This page is documentation about how the nlogox file format works as a part of the NetLogo application. At the time of authorship, the code described on this page has not yet been released and is still being tweaked. As always: the code is the truth. This document is a sort of general outline on where to look for things and how to use them.

## General Aims of .nlogox 

The old .nlogo / .nlogo3d formats had the following problems:

* Hard for users to work with
* Users can generate bugs with certain inputs
* Hard for developers to change
* Can’t add new things or new types of things
* Must contain lots stuff we don’t need or use anymore
* Separate files for 2D / 3D even when 90% of information is the same

The goals of the .nlogox format are:

* Allow for greater extensibility and flexibility
* Allow the addition of new data sections (extensions, plugins, bsearch, etc)
* Easier to develop tools for:
  * Model viewing / editing (ex: modeling-commons-like tools)
  * Mass model changes (ex: all view widgets are same size / location)
  * Model changes at load time (ex: LevelSpace could find all plots in a model)
* Unify NetLogo 2D/3D file formats
* Continue using shared load code between desktop and web

## High-level architectural overview

The general shape of the architecture is as follows:

* The [XML Format Library](https://github.com/NetLogo/xml-format-library) (private repo) makes available a set of classes to transform an `xsd` file into Scala readers/writers
* NetLogo's `model.xsd` file is used as an input to generate code which reads/writes .nlogox files to classes defined in the NetLogo application
* The readers and writers use the runtime part of the the format library to process XML in a manner that should work on both the JVM and Scala-JS runtimes. (At the time this document was being prepared, the necessary Scala-JS wrapper classes had not yet been written, but they should be relatively straightforward).
* NetLogo uses [the same fileformat](https://github.com/NetLogo/NetLogo/blob/hexy/netlogo-core/src/main/fileformat/package.scala#L44) techniques with loaders and serializers to make the .nlogox format available to the application's standard loader.

## Changes resulting from .nlogox adoption

Prior to adopting .nlogox, NetLogo made a number of assumptions about file formats which made it somewhat brittle. In the process of undoing those assumptions, some fairly significant architectural changes were made.

### Arity considerations

NetLogo 6.0.2 and earlier have a fixed concept of arity per-application. If you open NetLogo, you are always in 2D mode (although you can view the 2D world in a 3D window) and if you open NetLogo 3D, you are always in 3D mode. This meant that all file saving and loading assumed that one type of file was being written / read and one type of world was being used (either 2D or 3D). Changing this required a number of relatively small changes where a value that had once been static became injected and/or dynamic. It also required a number of fixes which were more central to the primary functions of NetLogo. These include:

* The consolidation of `AbstractWorkspace` and `AbstractWorkspaceScala` into a single `AbstractWorkspace` (written in Scala)
* Changes to how the world is instantiated into the workspace (classes like `HeadlessModelOpener`).
* Changes to tests. Tests which formerly tied their operation directly to the static is2D / is3D values now decide whether to run tests in 2D, 3D, or in both.
* The ability to switch between 2D and 3D modes within the NetLogo application. For now, this is implemented in a somewhat clunky way, but the hope is that over time this process will become smoother.
* Changes to the way NetLogo launches itself resulting from the prior item
* Changes to the way NetLogo is packaged for distribution stemming from the prior two items

### Changes to Workspace initialization

In NetLogo 6.0.2 and prior, the workspace was initialized along with its dependencies, frequently introducing dependency cycles. For instance, workspace had a field for `evaluator: Evaluator`, but `Evaluator` depended on `Workspace`! This sort of system made it hard to initialize and re-use the workspace, and it meant that workspace was passed as a dependency to client classes "half-initialized". As part of the effort to clean and consolidate workspace, `WorkspaceDependencies` was introduced. This trait lists all objects needed by a workspace to start. Some of these depend on each other in turn, but that configuration is done outside of the workspace. The primary implementation of `WorkspaceDependencies` is in `WorkspaceConfig`, which uses the builder pattern to allow classes which need a workspace to incrementally construct its dependencies. A dependency diagram for a typical NetLogo workspace and collaborators looks like this:

[[workspace-deps.png]]

### Changes to information available at the time extensions are loaded

### Changes to the way active model contents are determined

In 6.0.2 and older, `ModelSaver` was responsible for holding on the the current state of the world and workspace where it was needed for things like saving the file. It did this primarily by querying methods on `org.nlogo.app.App`, which in turn queried various methods on interface items, the workspace, and the world. This meant that 
