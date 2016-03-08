To hack on NetLogo, you'll need to know the following.

## Quick start

```text
git clone https://github.com/NetLogo/NetLogo.git
cd NetLogo
git submodule update --init
./sbt all
```

If this works, it will download stuff and build jars and other build products.

To run our automated test suites (takes about 20 minutes):

```text
./nightly.sh
```

If it fails with a bunch of errors about missing extensions and/or models, you probably forgot to do `git submodule update --init`.

To run the GUI (on branches where there is one):
```text
./sbt run
```

### Which branch?

Most people will want to work on the `5.x` branch, which is the default.

The other major branch is `hexy`.  This will be the next major release of NetLogo.

There used to be a `headless` branch, for the version of NetLogo used by Tortoise, but that's now in its own repository over at https://github.com/NetLogo/NetLogo-Headless.

For more details on all our development branches, see [[Branches]].

## Prerequisites

### Operating systems

#### Windows

This is not currently supported.

#### Mac

On a Mac, Mac OS X 10.8 or 10.9 is required (probably; at least, no effort is going into testing or maintaining the build on older OS versions).  You must install Xcode, a free download from Apple through the App Store. Once Xcode is installed, you must also run Xcode and install the optional Command Line Tools component.

#### Linux

On Linux, the build has only been tested at Northwestern using a Sun JDK, not OpenJDK.  Who knows, a recent OpenJDK version might work.

Our build script expects the JDK to be in `/usr/lib/jvm/java-6-sun`. This is where the Sun JDK is normally found on Ubuntu. (The easiest way to install the Sun 6 JDK on Ubuntu is to use the script at https://github.com/flexiondotorg/oab-java6. After running the script, run `sudo apt-get install sun-java6-jdk`.)

If don't already have the right JDK in the right location, you can either:

 * install it there
 * make a symbolic link from `/usr/lib/jvm/java-6-sun` to the real location
 * just edit the `sbt` script to point to the right path

The disadvantage of the last option is that you might need to be careful about not committing the change to version control, or if you do, not accidentally including the change in pull requests, etc.

Some extension builds may also require [curl](http://curl.haxx.se/), which might not be installed by default (on Ubuntu, you can `sudo apt-get install curl`; on Mac OS X, the same if you use Fink, or `brew install curl` if you use Homebrew).

Another issue that you will likely face on Linux is the need for QTJava.jar in order to build the QTJ extension (on branches that include it). This file is usually not available on Linux systems, and Apple does not permit us to redistribute it. The easiest way to deal with this is to find QTJava.zip on a Mac or Windows system with QuickTime installed, copy it to your home directory, and rename it to QTJava.jar. The QTJ extension's build will then copy it from there at the time of building.

### Tools

You'll need a Java 6 JDK, a Git client, and GNU Make (some extension builds on at least some branches may still use it).

You don't need to install Scala or SBT.  The build will pull them down for you and use them, without needing to have them installed systemwide.

## Java version

On `5.x` we support Java 5 and up for our users, and on `6.x`, Java 7 and up.  On the former branch, developers must run SBT on Java 6, not Java 7.  On the latter, Java 7 is required.

## Scala version

As of April 2014:

* the `5.x` branch uses Scala 2.9.2 (and will likely always remain on 2.9.x)
* the `6.x` branch uses Scala 2.10.4

If you want to double-check, look for the `scalaVersion` property in `build.sbt`.

There is an experimental `scala-2.11` branch over in the NetLogo-Headless repository. As of August 2014, no work has been done on a possible upgrade of the GUI codebase to Scala 2.11.

## About the build

Our main build tool is SBT (Simple Build Tool) version 0.12 (`5.x` branch) or 0.13 (other branches).  SBT itself is written in Scala and is popular in the Scala community. SBT build files are themselves written in Scala (in `build.sbt` and `project/*.scala`).  Note that some extensions still have Makefiles instead of SBT builds.

You should run `git submodule update --init` and `./sbt all` once to get started.  Running `./nightly.sh` (or `./nightly.sh --clean`) runs `./sbt all` and also runs our automated tests.

After having run `./sbt all` once, often you can just work in SBT. `./sbt` to start it up, then `test`, `test-fast`, `package` (builds JARs), `run`, etc.

`6.x` has a main project and a `headless` subproject.  (`5.x` predates this split.)

`./sbt run` runs the GUI, and (after running `./sbt package`) `bin/shell.sh` runs the NetLogo shell (`org.nlogo.headless.Shell`), which is like a terminal-based Command Center.

### Headless subproject (6.x branch only)

We use sbt's subproject feature to separate the code for the NetLogo GUI from the rest of the code. The core code is in the `headless` subproject. You can restrict most sbt commands to just the subproject by prefacing the command with `headless/`. So for example, `headless/test` will run only the headless tests, without even attempting to recompile the GUI code. This is useful, for example, if you want to work on the headless code without worrying yet about what impact your changes have on the GUI code.

### Submodules

Some pieces of the full NetLogo package are kept in separate repositories, using git's submodules feature.

The Models Library is also in a separate repo. All of the NetLogo branches use the 6.x branch of this repo.

And each bundled extension lives its in own repo, to make it easier for extension developers to build and fork them individually.  (Extensions generally have a branch for each major NetLogo version.)

### Incremental build

SBT supports incremental building. Run `./sbt` to enter the SBT shell, then issue commands like `compile` (compile the main tree), `test:compile` (compile the tests too), `run` (launch the GUI), `fast:test` (run just those automated tests that run very quickly), `medium:test` (run just fast and medium-fast tests), `slow:test` (run just the slow tests), or plain old `test` (run all the tests).

## Tests

All of our automated tests use the ScalaTest test framework.

`./nightly.sh` runs the whole test suite in several different ways (2D and 3D, bytecode generator on and off).  Note that running all of the tests takes a long time (20-30 minutes).

If you want to be more sure everything is built from scratch, you can do `./nightly.sh --clean` instead.

## IDEs

Even if you setup an IDE with your project, you still need to run `./sbt all` in order to do the initial build.

## Version control

Pro Git (Apress, [available online](http://git-scm.com/book/)) is a good intro book. The O'Reilly book is more in-depth, but works less well as a practical tutorial.

## Debugging

You should be able to debug using the IntelliJ debugger.  It understands Scala, sort of.

When not using a debugger, the following three calls are your best friends:

  * `println(...)`
  * `throwable.printStackTrace()`
  * `Thread.currentThread.dumpStack()`

JVisualVM is also really useful. It comes with the Mac OS X Developer Tools; type `jvisualvm` to run it. It has a profiler and heap analyzer, can grab thread dumps, etc.

## Building release bundles

### 5.x and 6.x branches

`bin/release.sh` handles part of this.  To build Windows installers you'll need to buy a license for Install4J, which is a commercial product.  The release script will ask you if you want to skip this step and just build a Mac disk image and Linux tarball.

Before running the release script, you may want to build sample model preview images first using `./sbt previews`, if you want the images to be included in the release bundles.

Copious detail on the whole release process is in [[Releasing]].

## Source tree

Sources are in the `src` directory, split into `main` and `test`. Java and Scala are mixed in the same directories rather than segregated.

A few Java sources are automatically generated using JFlex, a lexer generator, or using custom Scala code. The input files for this are in `project/build/autogen`. The generated code is not kept in version control.

Version-controlled resources are in the `resources` directory.  (Some internationalization-related resources are auto-generated and stored in `target/resource_managed`.)

## Other directories

The following directories are accessed when you run the application:

 * `docs` -- User Manual in HTML. See [#616](https://github.com/NetLogo/NetLogo/issues/616)
 * `models` -- Models Library
 * `extensions` -- submodules (see above) of the bundled extensions
 * `lib` -- native libraries for those libraries that use JNI

These files and directories are not accessed by the application:

 * `build.sbt` (file) and `project` (directory) -- SBT build
 * `dist` -- files associated with distributing NetLogo to end users

Plus there are some extra files and directories at the root:

 * `bin`, `models/bin` -- scripts used during development. most of them are written in Scala and run inside a shell script wrapper.
 * `target` -- SBT puts build products here
 * `tmp` -- some of our tests put temporary stuff here; `bin/release.sh` uses it too

## More SBT tasks

 * `tc`: runs org.nlogo.headless.TestCommands (to run one file do e.g. `tc Generator`)
 * `tr`: runs org.nlogo.headless.TestReporters (to run one file do e.g. `tr Lists`)
 * `te`: runs org.nlogo.headless.TestExtensions (to run just one file do e.g. `te array`)
 * `tm`: runs org.nlogo.headless.TestModels (to run just one file do e.g. `tm Fire`)
 * `testOnly`: runs a specific case given by a full-qualified class name (e.g. `testOnly org.nlogo.generator.TestHelperMethodSafe`)
 * `depend`: looks for dependencies between packages that aren't supposed to depend on each other; see Architecture for a list of what dependencies are and aren't allowed. included in `nightly.sh`
 * `pmd`: run PMD to check Java source files for flawed/suspicious code
 * `bench`: runs the engine benchmarks
 * `dump`

this list isn't necessarily complete or up-to-date

## Extra scripts

There are also some scripts in the `bin` directory that do useful things. 

 * `bin/shell.sh`: does `run-main org.nlogo.headless.Shell` inside `rlwrap`, so you get a headless "command center" with GNU Readline niceness
 * `bin/benches.scala`: repeatedly runs our entire benchmark suite. suitable for overnight runs. See [[Benchmarking]]
 * `bin/profile.scala`: runs benchmark models under the HProf profiler, dumping results to `tmp/profiles`, suitable for viewing with PerfAnal

this list isn't necessarily complete or up-to-date
