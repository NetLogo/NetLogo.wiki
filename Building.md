# Building

## Quick start

```
git clone git@github.com:NetLogo/NetLogo.git
cd NetLogo
./nightly.sh
```

If this works, it will download stuff, build jars, and run automated tests. The full test suite takes about 20 minutes to run.

To run the GUI:
```
make
bin/sbt go
```

## Prerequisites

### Operating system

On a Mac, Mac OS X 10.7 is recommended.  10.6 will probably work.  10.5 and 10.4 probably won't. You must install the Developer Tools, a free download from [Apple](http://connect.apple.com).

On Linux, the build has only been tested at Northwestern using a Sun JDK, not OpenJDK.  Who knows, a recent OpenJDK version might work.  The build expects the JDK to be somewhere specific. If your system doesn't match you can make a symlink, or just edit the build files.

Building on Windows isn't currently supported. If you're on Windows, you might take it on yourself to make the build work on Windows, or you might run Linux inside Windows on a virtual machine, and keep the source tree in a shared directory so you're free to build on Linux yet edit code and/or run NetLogo in Windows.

### Tools

You'll need a Java 6 JDK, GNU Make, and a Git client.

You don't need to install Scala or SBT.  The build will pull them down for you and use them, without installing them systemwide.

## About the build

The NetLogo build is currently in a transitional state.  Originally the whole build was in the Makefile.  Some of it is still there, but much of it is now in SBT (Simple Build Tool), version 0.7.  We plan to SBT 0.11 soon.

You must run `make` once to get started. After that often you can just work in SBT. `bin/sbt` to start sbt, then `test`, `test-fast`, `go`, etc.

A further complication is that various pieces of the full NetLogo package are kept in separate repositories.  So that the main repo contains only open-source code, the Models Library is kept in a separate public Git repo on Assembla.  And each bundled extension lives its in own repo, to make it easier for extension developers to build and fork them individually.  The Makefile will automatically pull down read-only copies of the external repos.  Or, `make repos` will attempt to pull down copies you can commit to directly, if you have the rights.

### Incremental build

After you've run `make` once, incremental builds can be done within SBT. Run `bin/sbt` to enter the SBT shell, then issue commands like `compile` (compile the main tree), `test-compile` (compile the tests too), `go` (launch the GUI), `test-fast` (run just those automated tests that run very quickly), `test-medium` (run just fast and medium-fast tests), `test` (run all the tests).

## Tests

All of our automated tests use the ScalaTest test framework. `nightly.sh` runs the whole test suite in several different ways (2D and 3D, bytecode generator on and off). `bin/sbt test-fast`

## IDEs

Files for building with IntellIJ IDEA are included.  This supplements the command-line build rather than replacing it; you still need Make and SBT in order to do the initial build.

## Version control

Pro Git (Apress) is a good intro book. The O'Reilly book is more in-depth, but works less well as a practical tutorial.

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

Copious detail on the whole release process is in `devel/building.txt`. We keep the instructions in version control rather than on the devel wiki because the instructions can be different for different branches.
