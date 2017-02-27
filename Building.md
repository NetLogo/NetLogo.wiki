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
./sbt netlogo/run
```

### Which branch?

Most people will want to work on the `5.x` branch, which is the default.

The other major branch is `hexy`.  This will be the next major release of NetLogo.

There used to be a `headless` branch, for the version of NetLogo used by Tortoise, but that's now in its own repository over at https://github.com/NetLogo/NetLogo-Headless.

For more details on all our development branches, see [[Branches]].

## Prerequisites

### Operating systems

#### Windows

While not currently supported for 5.x, we hope to add Windows sbt support in hexy.
The 5.x build runs on Windows using Cygwin, but you will need to ensure that Cygwin installs the necessary dependencies.

#### Mac

On a Mac, Mac OS X 10.8 or 10.9 is required (probably; at least, no effort is going into testing or maintaining the build on older OS versions).  You must install Xcode, a free download from Apple through the App Store. Once Xcode is installed, you must also run Xcode and install the optional Command Line Tools component.

#### Linux

On Linux, the build has only been tested at Northwestern using a Sun JDK, not OpenJDK.  Who knows, a recent OpenJDK version might work.

On 5.x, our build script looks for the JDK in the following locations, in order: `/usr/lib/jvm/java-6-sun`, `/usr/lib/jvm/jdk1.6.0_45`, `$JAVA_HOME`. These are typical locations for the Sun JDK on Ubuntu. (The easiest way to install the Sun 6 JDK on Ubuntu is to use the script at https://github.com/flexiondotorg/oab-java6. After running the script, run `sudo apt-get install sun-java6-jdk`.)

If don't already have the right JDK in the right location, you can either:

 * Install it there
 * Set `JAVA_HOME` in your shell `.rc` (or in any other way)
 * Make a symbolic link from `/usr/lib/jvm/java-6-sun` to the real location
 * Just edit the `sbt` script to point to the right path

The disadvantage of the last option is that you might need to be careful about not committing the change to version control, or if you do, not accidentally including the change in pull requests, etc.

Some extension builds may also require [curl](http://curl.haxx.se/), which might not be installed by default (on Ubuntu, you can `sudo apt-get install curl`; on Mac OS X, the same if you use Fink, or `brew install curl` if you use Homebrew).

Another issue that you will likely face on Linux is the need for QTJava.jar in order to build the QTJ extension (on branches that include it). This file is usually not available on Linux systems, and Apple does not permit us to redistribute it. The easiest way to deal with this is to find QTJava.zip on a Mac or Windows system with QuickTime installed, copy it to your home directory, and rename it to QTJava.jar. The QTJ extension's build will then copy it from there at the time of building.

The following are needed to build hexy in ubuntu:
* `git`
* `java` (and friends) installed with `update-alternatives`
* `curl`
* `pandoc`
* `nodejs` (if building parserJS for tortoise)

### Tools

You'll need a Java 8 JDK and a Git client.

You don't need to install Scala or SBT.  The build will pull them down for you and use them, without needing to have them installed systemwide.

## Java version

On `hexy`, Java 8.  On the `5.x` branch, developers must run SBT on Java 6.

## Scala version

As of January 2017:

* the `hexy` branch uses Scala 2.12.1 (and will continue to upgrade within the 2.12 series)
* the `5.x` branch uses Scala 2.9.2 (and will likely always remain on 2.9.x)

If you want to double-check, look for the `scalaVersion` property in `build.sbt`.

## About the build

Our main build tool is SBT (Scala Build Tool) version 0.13.  SBT itself is written in Scala and is popular in the Scala community. SBT build files are themselves written in Scala (in `build.sbt` and `project/*.scala`).  Note that some extensions still have Makefiles instead of SBT builds on the `5.x` branch.

You should run `git submodule update --init` and `./sbt all` once to get started.  Running `./nightly.sh` (or `./nightly.sh --clean`) runs `./sbt all` and also runs our automated tests.

After having run `./sbt all` once, often you can just work in SBT. `./sbt` to start it up, then `test`, `test-fast`, `package` (builds JARs), `run`, etc.

`hexy` has several projects. See [[the wiki page on Hexy build architecture|Build-Architecture-(hexy)]]. In sbt you can run a particular command on a particular project by prefixing the command with the name of the project and a slash. So compiling the netlogo project (on the hexy branch) becomes `./sbt netlogo/compile`.



### Submodules

Some pieces of the full NetLogo package are kept in separate repositories, using git's submodules feature. The Models Library, as well as each bundled extension live in individual repos, to make it easier for extension developers to build and fork them individually. Each extension submodule should have a `5.x` and a `hexy` branch, each of their respective HEADs tracked by the HEAD of the respective NetLogo branch.

### Incremental build

SBT supports incremental building. Run `./sbt` to enter the SBT shell, then issue commands like `compile`, which compiles the main tree. A table of some common tasks and the appropriate sbt command for each of them on each branch is below.

| Task Description | 5.x | hexy |
-------------------|-----|-----------
| Compile | `compile` | `netlogo/compile` |
| Run | `run` | `netlogo/run` |
| Run NetLogo Shell | `runMain org.nlogo.headless.Shell` | `netlogo/runMain org.nlogo.headless.Shell` |
| run quick tests | `fast:test` | `netlogo/test:fast` |
| run fast and medium-fast tests | `medium:test` | `netlogo/test:medium` |
| run slow tests only | `slow:test` | `netlogo/test:slow` |
| run a specific test | N/A | `netlogo/testOnly <test class> -- -z <test name>` |

## Tests

All of our automated tests use the ScalaTest test framework.

`./nightly.sh` runs the whole test suite in several different ways (2D and 3D, bytecode generator on and off).  Note that running all of the tests takes a long time (20-30 minutes).

If you want to be more sure everything is built from scratch, you can do `./nightly.sh --clean` instead.

### Which tests do I run?

How can you be confident that your changes haven't broken anything? Our first line of defense is the compiler. A build that fails to compile is a broken build. Our last line of defense is Travis, which does some fairly exhaustive checking of the NetLogo internals to ensure that the build is good in corner cases that your tests may not cover. However, you can save a lot of time by testing the appropriate components before pushing to Travis.

Ideally, the right way to get confidence in your changes is by writing a test that fails *before* you write any code, then write and/or change the code so that the test passes. This ensures that the test is correct and any future changes which break your code will result in a failing test. In general, when cleaning up or making small changes to existing code, you should run locally `test:fast` and all appropriate tests for the particular unit of code you changed with `testOnly`.

The exceptions to this rule are changes which alter NetLogo primitives or the operation of the NetLogo engine. These have a bit more testing around them to ensure they work correctly. They are tested in three primary ways:

1. They are tested by a suite of language tests (`tc`, `tr`, etc.)
2. They are tested by model checksums, which ensure that each model produces the same output. These can be updated by running `netlogo/dump all`. Note that (unless the models library has been updated) changes to the benchmarks file usually mean that you have broken something. There are exceptions, but you should understand why the benchmarks are changing and have confidence about why they're being changed.
3. They are tested to make sure the generated source for them is suitable for use in automatically generated primitives. This is done by dumping the JVM-generated source of a few benchmark files into `test/benchdumps`. These benchdumps can be updated with `netlogo/dump bench`. Only changes to primitives or the code generator should result in changes to the benchdump files, and these changes should be checked with caution to ensure correctness and performance.

## IDEs

Even if you setup an IDE with your project, you still need to run `./sbt all` in order to do the initial build.
No IDE files are checked into the source tree.
If you use Eclipse, you may be able to use the [`sbteclipse`](https://github.com/typesafehub/sbteclipse) plugin to generate an eclipse build configuration.
If you use IntelliJ, you may be able use the sbt project import tool in IntelliJ (sbt plugin) to create a Project.
Please note that both Eclipse and IntelliJ are likely to miss `sbt` tasks used to build the project.
If you're just looking to build the project without the command line, you might also check out [Lightbend Activator](http://www.lightbend.com/activator/download) which wraps sbt in a nice web UI.
Note that you will still need to provide Activator with the correct java home depending on which branch of NetLogo you check out.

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

See [[Releasing]] for details.

## Source tree

Sources are in the `src` directory, split into `main` and `test`. Java and Scala are mixed in the same directories rather than segregated.

A few Java sources are automatically generated using JFlex, a lexer generator, or using custom Scala code. The input files for this are in `project/build/autogen`. The generated code is not kept in version control.

Version-controlled resources are in the `resources` directory.  (Some internationalization-related resources are auto-generated and stored in `target/resource_managed`.)

## Other directories

The following directories are accessed when you run the application:

 * `netlogo-gui/docs` -- User Manual in HTML. See [#616](https://github.com/NetLogo/NetLogo/issues/616)
 * `models` -- Models Library
 * `extensions` -- submodules (see above) of the bundled extensions
 * `netlogo-gui/natives` -- native libraries for those libraries that use JNI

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
 * `testOnly`: runs a specific test given by a class name (e.g. `testOnly org.nlogo.generator.TestHelperMethodSafe`)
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

## Miscellaneous

### How to fix bintray warnings

If you don't have bintray credentials setup, you will see errors like: "Missing bintray credentials /Users/yourname/.bintray/.credentials. Some bintray features depend on this." You can fix these errors by creating the file suggested and adding the following text to it:

```
realm = Bintray API Realm
host = api.bintray.com
user = 
password = 
```

### Git warnings on windows

If building on Windows, you may see an error similar to the following:

```
[error] fatal: 'submodule' appears to be a git command, but we were not
[error] able to execute it. Maybe git-submodule is broken?
```

As part of building extensions, NetLogo tries to checkout all git submodules to make sure you have the latest of each extension before building. On Windows, this sometimes fails with the error above. When the Windows git installer (not cygwin git) is used and configured to have `git` work in the Windows command prompt, this error should not appear.