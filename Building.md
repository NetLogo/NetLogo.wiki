To hack on NetLogo, you'll need to know the following.

## Which branch?

These instructions are for the `master` branch, which will eventually become NetLogo 5.1.  If you want to work in a 5.0.x context instead, you'll want to work on the `5.0.x` branch.

If you're working on Tortoise and/or Teletortoise, that is happening on the `headless` and `tortoise` branches.

## Quick start

```text
git clone git://github.com/NetLogo/NetLogo.git
cd NetLogo
git checkout 5.0.x
./sbt all
```

Substitute some other branch name for `5.0.x` if appropriate.

If this works, it will download stuff and build jars and other build products.

To run our automated test suites (takes about 20 minutes):

```text
./nightly.sh --noclean
```

To run the GUI (on branches where there is one):
```text
./sbt run
```

### A note on permissions

The URL used above with `git clone` is read-only. If you're a committer, use `git@github.com:NetLogo/NetLogo.git` instead. If you're not a committer, but you want a repo you can push changes to, fork this repo on GitHub, then use `git@github.com:YourNameHere/NetLogo.git`.

## Prerequisites

### Operating systems

#### Windows

Please see [[Building on Windows]].

#### Mac

On a Mac, Mac OS X 10.8 is required (probably; at least, no effort is going into testing or maintaining the build on older OS versions).  You must install Xcode, a free download from [Apple](http://connect.apple.com). Once Xcode is installed, you must also run Xcode and install the optional Command Line Tools component.

#### Linux

On Linux, the build has only been tested at Northwestern using a Sun JDK, not OpenJDK.  Who knows, a recent OpenJDK version might work.

Our build script expects the JDK to be in `/usr/lib/jvm/java-6-sun` (or, on `headless` and `tortoise`, something similar for Java 7). This is where the Sun JDK is normally found on Ubuntu. (The easiest way to install the Sun 6 JDK on Ubuntu is to use the script at https://github.com/flexiondotorg/oab-java6. After running the script, run `sudo apt-get install sun-java6-jdk`.)

If don't already have the right JDK in the right location, you can either:

 * install it there
 * make a symbolic link from `/usr/lib/jvm/java-6-sun` to the real location
 * just edit the `sbt` script to point to the right path

The disadvantage of the last option is that you might need to be careful about not committing the change to version control, or if you do, not accidentally including the change in pull requests, etc.

Some extension builds may also require [curl](http://curl.haxx.se/), which might not be installed by default (on Ubuntu, you can `sudo apt-get install curl`; on Mac OS X, the same if you use Fink, or `brew install curl` if you use Homebrew).

Another issue that you will likely face on Linux is the need for QTJava.jar in order to build the QTJ extension (on branches that include it). This file is usually not available on Linux systems, and Apple does not permit us to redistribute it. The easiest way to deal with this is to find QTJava.zip on a Mac or Windows system with QuickTime installed, copy it to your home directory, and rename it to QTJava.jar. The QTJ extension's build will then copy it from there at the time of building.

### Tools

You'll need a Java 6 JDK (unless you're working on `headless` or `tortoise`, where you'll need a Java 7 JDK instead), a Git client, and GNU Make (some extension builds on at least some branches may still use it).

You don't need to install Scala or SBT.  The build will pull them down for you and use them, without needing to have them installed systemwide.

## Java version

On `5.0.x` and `master`, we support Java 6 and up for our users. Developers must run SBT on Java 6, not Java 7.

On `headless` and `tortoise`, everything is Java 7.

## Scala version

As of July 2013:

* the `5.0.x` branch uses Scala 2.9.2 (and will likely always remain on 2.9.x)
* the `master` branch uses Scala 2.10.2 (but might move to 2.11 eventually)
* the `headless` and `tortoise` branches use Scala 2.10.2 right now, but will very likely move to 2.11

If you want to double-check, look for the `scalaVersion` property in `build.sbt`.

There is an experimental `scala-2.11` branch, branched off `headless`.

## About the build

Our main build tool is SBT (Simple Build Tool) version 0.12.  (As of July 2013, we have an experimental `sbt-0.13` branch, which some of our branches might move to.)  (Some of the extensions still have Makefiles instead, though.)  SBT itself is written in Scala and is popular in the Scala community. SBT build files are themselves written in Scala (in `build.sbt` and `project/*.scala`).

You should run `./sbt all` once to get started.  Running `./nightly.sh` (or `./nightly.sh --noclean`) runs `sbt all` and also runs our automated tests.

After having run `./sbt all` once, often you can just work in SBT. `./sbt` to start it up, then `test`, `test-fast`, `package` (builds JARs), `run`, etc.

`master` has a main project and a `headless` subproject.  (`5.0.x` predates this split. `headless` is headless-only, so such a split wouldn't even apply.)

`sbt run` runs the GUI, and (after running `sbt package`) `bin/shell.sh` runs the NetLogo shell (`org.nlogo.headless.Shell`), which is like a terminal-based Command Center.

### Headless subproject (master branch only)

We use sbt's subproject feature to separate the code for the NetLogo GUI from the rest of the code. The core code is in the `headless` subproject. You can restrict most sbt commands to just the subproject by prefacing the command with `headless/`. So for example, `headless/test` will run only the headless tests, without even attempting to recompile the GUI code. This is useful, for example, if you want to work on the headless code without worrying yet about what impact your changes have on the GUI code.

### Submodules

Some pieces of the full NetLogo package are kept in separate repositories, using git's submodules feature.

So that the main repo contains only open-source code, the Models Library is kept in a separate public Git repo on Assembla. All of the NetLogo branches use the master branch of this repo.

And each bundled extension lives its in own repo, to make it easier for extension developers to build and fork them individually.

SBT will automatically pull down read-only copies of all of the external repos.  If you are NetLogo committer, you can run `bin/submodules.sh` to replace the origin URLs with ones you can push to if you have the rights on GitHub and/or Assembla.

### Incremental build

SBT supports incremental building. Run `./sbt` to enter the SBT shell, then issue commands like `compile` (compile the main tree), `test:compile` (compile the tests too), `run` (launch the GUI), `fast:test` (run just those automated tests that run very quickly), `medium:test` (run just fast and medium-fast tests), `slow:test` (run just the slow tests), or plain old `test` (run all the tests).

## Tests

All of our automated tests use the ScalaTest test framework.

`./nightly.sh` runs the whole test suite in several different ways (2D and 3D, bytecode generator on and off).  Note that running all of the tests takes a long time (20-30 minutes).  You can save some time by running `./nightly.sh --noclean` instead, which doesn't delete existing build products first.

## IDEs

Files for building with IntelliJ IDEA are included.  See [[Building with IntelliJ]].  This supplements the command-line build rather than replacing it; you still need to run SBT in order to do the initial build. The same can be said for [[Building with Eclipse]].

## Version control

Pro Git (Apress, [available online](http://progit.org/book/)) is a good intro book. The O'Reilly book is more in-depth, but works less well as a practical tutorial.

## Debugging

You should be able to debug using the IntelliJ debugger.  It understands Scala, sort of.

When not using a debugger, the following three calls are your best friends:

  * `println(...)`
  * `throwable.printStackTrace()`
  * `Thread.currentThread.dumpStack()`

JVisualVM is also really useful. It comes with the Mac OS X Developer Tools; type `jvisualvm` to run it. It has a profiler and heap analyzer, can grab thread dumps, etc.

## Building release bundles

### 5.0.x and master branches

`bin/release.sh` handles this.  To build Windows installers you'll need to buy a license for Install4J, which is a commercial product.  The release script will ask you if you want to skip this step and just build a Mac disk image and Linux tarball.

Before running the release script, you may want to build sample model preview images first using `./sbt previews`, if you want the images to be included in the release bundles.

Copious detail on the whole release process is in [[Releasing]].

### Headless branch

`sbt package` builds `target/NetLogoHeadless.jar`.  We don't (as of August 2013) have a system in place yet for publishing these jars anywhere. For now, as a stopgap, we are manually renaming the jar to include the abbreviated SHA1 of the commit it was built from, then manually `scp`ing the jar to the `/usr/local/www/devel` directory on the CCL web server.

## Source tree

Sources are in the `src` directory, split into `main` and `test`. Java and Scala are mixed in the same directories rather than segregated.

A few Java sources are automatically generated using JFlex, a lexer generator, or using custom Scala code. The input files for this are in `project/build/autogen`. The generated code is not kept in version control.

Version-controlled resources are in the `resources` directory.  (Some internationalization-related resources are auto-generated and stored in `target/resource_managed`.)

## Other directories

The following directories are accessed when you run the application:

 * `docs` -- User Manual in HTML
 * `models` -- Models Library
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
 * `depend`: looks for dependencies between packages that aren't supposed to depend on each other; see Architecture for a list of what dependencies are and aren't allowed. included in `nightly.sh`
 * `pmd`: run PMD to check Java source files for flawed/suspicious code
 * `bench`: runs the engine benchmarks
 * `dump`

this list isn't necessarily complete or up-to-date

## Extra scripts

There are also some scripts in the `bin` directory that do useful things. 

 * `bin/shell.sh`: does `run-main org.nlogo.headless.Shell` inside `rlwrap`, so you get a headless "command center" with GNU Readline niceness
 * `bin/benches.scala`: repeatedly runs our entire benchmark suite. suitable for overnight runs
 * `bin/profile.scala`: runs benchmark models under the HProf profiler, dumping results to `tmp/profiles`, suitable for viewing with PerfAnal

this list isn't necessarily complete or up-to-date
