Note: this page will remain here for archival purposes, but the final version of the XML format specification (first implemented in NetLogo 7.0.0) can be found [here](https://github.com/NetLogo/NetLogo/wiki/XML-File-Format).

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

Future authors and maintainers should strive to prevent circular dependencies, particularly involving the workspace, because it is such a critical component which many parts of the system use. Future maintainers may want to consider when it is possible and safe to "re-use" components between workspaces. Workspaces and their components are currently re-created from scratch when switching between 2D and 3D. Reusing some of these components would likely shave a bit of time off the startup of the changed arity.

Another change to be aware of is the addition of workspace `MessageCenter`. This class allows disparate parts of the workspace to communicate by exchanging messages. At the moment, it is primarily used by classes which want to know when the `Model` has changed in order to update relevant information they hold.

### Changes to information available at the time extensions are loaded

Because `ExtensionManager` no longer depends on the `Workspace`, it doesn't have access to the `Workspace` at the time extensions are loaded. This is expected to have a minor impact on some extensions, but is a necessary consequence. In return, extensions now have access to the active model at the time they are loaded and can inspect the widgets, code, and other properties at the time the extension manager calls them. Extensions are still able to access the workspace through `App.app.workspace`, but this is still not recommended.

### Changes to the way active model contents are determined

In 6.0.2 and older, `ModelSaver` was responsible for holding on the the current state of the world and workspace where it was needed for things like saving the file. It did this primarily by querying methods on `org.nlogo.app.App`, which in turn queried various methods on interface items, the `Workspace`, and the world. This meant that `App` had to know where to find all of the pieces of the model. Part of the great `Workspace` refactor moved responsibility for tracking the model out of a static class and into `ModelTracker`, a `Workspace` collaborator. This means that the methods used by `App` to query the GUI on-demand (right before a save) were no longer sufficient for tracking the model. These were replaced by the `ModelUpdate` event, which takes a `Model => Model` function. This event is handled by `GUIWorkspaceScala`, which instructs the `ModelTracker` to update the model accordingly.

## In-depth look at .nlogox processes

### Why XML?

XML was originally suggested by a former NetLogo maintainer. We spent a decent amount of time evaluating formats and found that the following criteria were important to us:

* Standardization. We needed a format which was widely supported and had good libraries on the JVM *and* in Javascript. Escaping and interchange needed to be handled properly and consistently.
* Avoiding load-time interpretation. As much as possible, we wanted a format which matched native NetLogo types in ways that didn't require us to have a working NetLogo parser to read model contents (which .nlogo/.nlogo3d did).
* Extensible. We wanted a format where it was possible to grow and change the model format over time.
* Human-Readable. We wanted a NetLogo user to be able to look at a model file and have some idea of what it was doing without reading a mountain of documentation. This was a key failing of the .nlogo/.nlogo3d format, particularly where widgets were concerned.
* Authorability / Whitespace Preservation. We wanted the model files to be editable. This ruled out JSON fairly early since multiline JSON strings aren't really human-authorable.

Alternative formats considered included [HOCON](https://github.com/lightbend/config/blob/master/HOCON.md) and [YAML](http://yaml.org/). Both of these had certain challenges. HOCON is an emerging standard and not yet fully supported in Javascript. HOCON is also slightly *too* flexible, permitting models which express the same contents to look wildly different. YAML would almost certainly have led to a fine implementation. The major advantage of XML over YAML is that YAML is whitespace-sensitive, particularly for multi-line strings. XML (when using `CDATA` for strings) gave us the right level of standardization and flexibility.

### The schema

The model.xsd schema contains all the information necessary to build readers/writers for the core NetLogo classes. There were / are several xsd code generators available, but we opted to build our own for the following reasons:

1. Simple domain classes. Many code generators wanted to generate reader/writer methods on the domain classes, complicating them and tying them to the particular XML library used.
2. Scala-JS compatibility. In particular, most of the code generators generated only Java code and it was important that NetLogo and NetLogo Web share model-loading code wherever possible.
3. API compatibility. We strive to avoid API breakage wherever possible and saw no need to change our `core`/`api` classes just to accommodate a code generator.

The schema is supplied to the xml-format-library reader/writer generator and it spits out classes for various file components (one for widgets, one for experiments, etc.). Note that the readers for simple sections (code, version, info) are written by hand. Having separate classes for each component lets us plug in to the loader / serializer system in fileformat the same way as .nlogo / .nlogo3d. This also allows us to share reader/writer classes between the JVM and JS ecosystems.

### Namespacing / Versioning

Once released, a particular nlogox format is immutable. Most of the techniques used to get forward-compatible XML schema result in schema which are less resilient (more use of sequence types over all types) and require making changes in a very awkward way. Instead of trying to accomplish this, we hope to add automatic conversion between format versions using xslt stylesheets. At the time this document is being authored, that particular project hasn't yet been started, but is believed to be feasible.

It is important to emphasize that the schema version should *not* be taken to indicate a particular version of NetLogo. Changes to the NetLogo language are independent of changes to the file format. Auto conversion, for instance, will not look at the version the schema has, but instead at the NetLogo version string included in the model.

### Documentation

Documentation is generated automatically for nlogox using an xsl stylesheet. The resulting file is included with the NetLogo documentation / user manual for anyone who wants to see it. When editing the model.xsd, be sure to adjust the documentation as you work.
