To hack on NetLogo, you'll need to know the following.

## Quick start

```text
git clone git://github.com/NetLogo/NetLogo.git
cd NetLogo
./sbt all
```

If this works, it will download stuff and build jars and other build products.

To run our automated test suites (takes about 20 minutes):

```text
./nightly.sh --noclean
```

To run the GUI:
```text
./sbt run
```

### A note on permissions

The URL used above with `git clone` is read-only. If you're a committer, use `git@github.com:NetLogo/NetLogo.git` instead. If you're not a committer, but you want a repo you can push changes to, fork this repo on GitHub, then use `git@github.com:YourNameHere/NetLogo.git`.

### A note on branches

The instructions above are for the `master` branch, which will eventually become NetLogo 5.1. If you want to work on `5.0.x`, add `git checkout 5.0.x` after `git clone`, and substitute `bin/sbt` for `./sbt`.

## Prerequisites

### Operating systems

#### Windows

Please see [this page](https://github.com/NetLogo/NetLogo/wiki/Building-on-Windows).

#### Mac

On a Mac, Mac OS X 10.7 or 10.8 is recommended.  10.6 might work.  You must install the Developer Tools, a free download from [Apple](http://connect.apple.com).

#### Linux

On Linux, the build has only been tested at Northwestern using a Sun JDK, not OpenJDK.  Who knows, a recent OpenJDK version might work.

The build expects the JDK to be in `/usr/lib/jvm/java-6-sun`. This is where the Sun JDK is normally found on Ubuntu. (The easiest way to install the Sun 6 JDK on Ubuntu is to use the script at https://github.com/flexiondotorg/oab-java6. After running the script, run `sudo apt-get install sun-java6-jdk`.)

If don't already have the right JDK in the right location, you can either:

 * install it there
 * make a symbolic link from `/usr/lib/jvm/java-6-sun` to the real location
 * just edit the build files to point to the right path. (there might be more than one file to edit; use `git grep` to make sure you get them all)

The disadvantage of the last option is that you might need to be careful about not committing the change to version control, or if you do, not accidentally including the change in pull requests, etc.

The make script will also require [curl](http://curl.haxx.se/), which might not be installed by default (on Ubuntu, you can `sudo apt-get install curl`).

Another issue that you will likely face on Linux is the need for QTJava.jar in order to build the QTJ extension. This file is usually not available on Linux systems, and Apple does not permit us to redistribute it. The easiest way to deal with this is to find QTJava.zip on a Mac or Windows system with QuickTime installed, copy it to your home directory, and rename it to QTJava.jar. The QTJ extension's make script will then copy it from there at the time of building.

### Tools

You'll need a Java 6 JDK, GNU Make, and a Git client.

You don't need to install Scala or SBT.  The build will pull them down for you and use them, without installing them systemwide.

## Java version

We still support Java 5. Be careful not to use API calls or language features from Java 6 or 7. If you can, configure your development environment to help you.

Increasing the minimum Java version to 6 for NetLogo 5.1 is a possibility. Mac OS X 10.6 is the oldest Mac OS to have a usable Java 6, so we'd be dropping support for 10.4 and 10.5.

## Scala version

NetLogo 5.0 and 5.0.1 use Scala 2.9.1.  Master uses 2.9.2.  2.9.1 and 2.9.2 are source and binary compatible, so it shouldn't matter which you're using.

## About the build

The NetLogo build is currently in a transitional state.  Originally the whole build was in the Makefile.  Some of it is still there, but much of it is now in SBT (Simple Build Tool), version 0.7.  We plan to move to SBT 0.11 soon.

(If you notice Scala 2.7.7 being downloaded during the build, that's because SBT 0.7 makes use of it internally. Once we move to SBT 0.11, everything will be Scala 2.9.1.)

You must run `make` once to get started. After that often you can just work in SBT. `bin/sbt` to start sbt, then `test`, `test-fast`, `go`, etc.

A further complication is that various pieces of the full NetLogo package are kept in separate repositories.  So that the main repo contains only open-source code, the Models Library is kept in a separate public Git repo on Assembla.  And each bundled extension lives its in own repo, to make it easier for extension developers to build and fork them individually.  The Makefile will automatically pull down read-only copies of the external repos.  Or, `make repos` will attempt to pull down copies you can commit to directly, if you have the rights.

### Incremental build

After you've run `make` once, incremental builds can be done within SBT. Run `bin/sbt` to enter the SBT shell, then issue commands like `compile` (compile the main tree), `test-compile` (compile the tests too), `go` (launch the GUI), `test-fast` (run just those automated tests that run very quickly), `test-medium` (run just fast and medium-fast tests), `test` (run all the tests).

## Tests

All of our automated tests use the ScalaTest test framework. `nightly.sh` runs the whole test suite in several different ways (2D and 3D, bytecode generator on and off). `bin/sbt test-fast`

## IDEs

Files for building with IntellIJ IDEA are included.  See [[Building with IntelliJ]].  This supplements the command-line build rather than replacing it; you still need Make and SBT in order to do the initial build.

## Version control

Pro Git (Apress, [available online](http://progit.org/book/)) is a good intro book. The O'Reilly book is more in-depth, but works less well as a practical tutorial.

## Debugging

You should be able to debug using the IntellIJ debugger.  It understands Scala, sort of.

When not using a debugger, the following three calls are your best friends:

  * `println(...)`
  * `throwable.printStackTrace()`
  * `Thread.currentThread.dumpStack()`

JVisualVM is also really useful. It comes with the Mac OS X Developer Tools; type `jvisualvm` to run it. It has a profiler and heap analyzer, can grab thread dumps, etc.

The Makefile has a `profile` target that will run NetLogo with profiling enabled, then after NetLogo exits, launch a simple profile data analyzer called PerfAnal.  If you want to use different arguments to the profiler, edit the Makefile.

## Building release bundles

`bin/release.sh` handles this.  To build Windows installers you'll need to buy a license for Install4J, which is a commercial product.  The release script will ask you if you want to skip this step and just build a Mac disk image and Linux tarball.

Before running the release script, you may want to build sample model preview images first using `sbt previews`, if you want the images to be included in the release bundles.

Copious detail on the whole release process is in `devel/release.txt`. We keep the instructions in version control rather than on the devel wiki because the instructions can be different for different branches.

## Source tree

Sources are in the `src` directory, split into `main` and `test`. Java and Scala are mixed the same directories rather than segregated.

A few Java sources are automatically generated using JFlex, a lexer generator, or using custom Scala code. The input files for this are in `project/build/autogen`. The generated code is not kept in version control.

## Other repositories

`models` comes from a Git repository on Assembla. The various subdirectories of `extensions` come from individual GitHub repositories. `Mathematica-Link` comes from a GitHub repo too.

There are standard solutions for building a project up out of sub-repositories with shared versioning, but we aren't using one yet. We should be. For now, there are Makefile targets for cloning the external repositories. One target pulls down read-only clones, the other target pulls down clones you can commit to if you have the rights.

## Other directories

The following directories are accessed when you run the application:

 * `resources/images` and `resources/system`
 * `docs` -- User Manual in HTML
 * `models` -- Models Library
 * `lib` -- native libraries for those libraries that use JNI

These directories are not accessed by the application:

 * `project` -- SBT build
 * `devel` -- documentation for developers, plus some useful Java code
 * `dist` -- files associated with distributing NetLogo to end users

Plus there are some extra files and directories at the root:

 * `Makefile` -- pieces of the build we haven't moved to SBT yet
 * `bin`, `models/bin` -- executables (some binaries, some scripts) used during development
 * `tmp` -- the Makefile puts temporary stuff here

## SBT and Makefile stuff

Here's an out-of-date list of commands and targets that may or may not still exist in either SBT or the Makefile.

 * netlogo  (the default target) : builds NetLogo
 * go : runs NetLogo
 * golite : runs the NetLogo applet (although actually it runs it as an application, not an actual applet, but nonetheless this is useful for testing)
 * gohubnet : runs the HubNet client
 * goshell : runs an interactive shell where you can type NetLogo commands and see the results
 * bench : runs the engine benchmarks
 * test : runs just the ScalaTest tests that run quickly
 * integrate: runs all the ScalaTest tests including the long slow ones
 * tc: runs org.nlogo.headless.TestCommands (optionally set TEST to run one file, e.g. `make tc TEST=Generator`)
 * tr: runs org.nlogo.headless.TestReporters (optionally set TEST to run one file, e.g. `make tr TEST=Lists`)
 * te: runs org.nlogo.headless.TestExtensions (optionally set TEST to run one file, e.g. `make tr TEST=Lists`)
 * tm: runs org.nlogo.headless.TestModels (optionally set TEST to run one file, e.g. `make tr TEST=Lists`)
 * profile : runs NetLogo with profiling enabled, then after you quit NetLogo, launches a profiler data analyzer
 * depend : looks for dependencies between packages that aren't supposed to depend on each other; see Architecture for a list of what dependencies are and aren't allowed
 * pmd : run PMD to check Java source files for flawed/suspicious code
