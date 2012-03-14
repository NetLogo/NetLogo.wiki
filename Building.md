To hack on NetLogo, you'll need to know the following.

## Quick start

```
git clone git://github.com/NetLogo/NetLogo.git
cd NetLogo
./nightly.sh
```

If this works, it will download stuff, build jars, and run automated tests. The full test suite takes about 20 minutes to run.

To run the GUI:
```
make
bin/sbt go
```

### A note on permissions

The URL used above with `git clone` is read-only. If you're a committer, use `git@github.com:NetLogo/NetLogo.git` instead. If you're not a committer, but you want a repo you can push changes to, fork this repo on GitHub, then use `git@github.com:YourNameHere/NetLogo.git`.

## Prerequisites

### Operating systems

#### Mac

On a Mac, Mac OS X 10.7 is recommended.  10.6 will probably work.  10.5 and 10.4 probably won't. You must install the Developer Tools, a free download from [Apple](http://connect.apple.com).

#### Linux

On Linux, the build has only been tested at Northwestern using a Sun JDK, not OpenJDK.  Who knows, a recent OpenJDK version might work.

The build expects the JDK to be in `/usr/lib/jvm/java-6-sun`. This is where the Sun JDK is normally found on Ubuntu. (The easiest way to install the Sun 6 JDK on Ubuntu is to use the script at https://github.com/flexiondotorg/oab-java6. After running the script, run `sudo apt-get install sun-java6-jdk`.)

If don't already have the right JDK in the right location, you can either:

 * install it there
 * make a symbolic link from `/usr/lib/jvm/java-6-sun` to the real location
 * just edit the build files to point to the right path. (there might be more than one file to edit; use `git grep` to make sure you get them all)

The disadvantage of the last option is that you might need to be careful about not committing the change to version control, or if you do, not accidentally including the change in pull requests, etc.

#### Windows

Overall, the process of getting NetLogo building on Windows isn't pretty; Windows is a few fluffy clouds short of being a development dream world (to say the least), so there's a copious amount of hoop-jumping that must be done in order to get the build running properly on Windows.  Fortunately for you, most of the work has already been done for you, and all that remains is following these instructions (which, admittedly, are pretty lengthy).

The first obstacle that needs to be overcome is Windows' lack of a nice POSIX layer, which is what has primarily held the Windows build back in the past, since much of the NetLogo build system relies upon common utilities that were made for POSIX-compliant/Unix-like operating systems (of which Windows is not one).  In order to remedy this problem, it is suggested that you build on Windows by using Cygwin, which is a POSIX layer for Windows (`setup.exe` for Cygwin can be acquired at http://cygwin.com/install.html).

**Special Instructions for Cygwin Setup:**

* In choosing an install directory for Cygwin, you are free to install it where ever you would like.  Regardless of what you choose, throughout the rest of these instructions, your Cygwin installation directory—which usually defaults to `C:\cygwin`—will be referred to as <code><b>%CYGWIN%</b></code>.

* When running Cygwin's `setup.exe`, you will be presented with a large list of extra packages that you can choose to install.  At the very least, ensure that you select these packages:

    * _git_ - For the initial cloning of the code repository; for version control of any commits/local code updates that you do; to be used by the build system for keeping things up to date; to be used diagnostically by some tests

    * _make_ - For interpreting makefiles (which are the crux of NetLogo's build system)

    * _python_ - For running some of the scripts that go off during the build

    * _curl_ - For dynamically retrieving required files for the build from the internet

    These are the packages that are absolutely necessary for running the full NetLogo build, but feel free to download any others that strike you as interesting for any particular reason.

* You must now create the directory <code><b>%CYGWIN%</b>\System\Library\Java\Extensions</code>, acquire a copy of `QTJar.zip` from a QuickTime installation, and place it into the aforementioned directory.

    * ***WHAT IS THIS?!***  This is something that is necessary for the build on NetLogo's `master` branch to succeed, due to `QTJar.zip` being required by the QTJ extension—though, the QTJ extension isn't used on the `core` branch, so, if you're _really_ opposed to this hack, you can certainly work on the `core` branch, instead.  The root of this problem is that we—Northwestern University—are not allowed to distribute QuickTime, as per Apple's licensing terms on it.  As a result of us not being able to distribute it ourselves (and, thus, being unable to ensure that the file is available at a location we're aware of on all platforms), the extension currently looks for the `QTJar.zip` file in its standard installation directory on Mac OS (which is `/System/Library/Java/Extensions`).  Through Cygwin on a Windows machine, that directory from Windows' perspective is actually <code><b>%CYGWIN%</b>\System\Library\Java\Extensions</code>, so that's where the file should go in order to satisfy the QTJ extension.  Yes, indeed, it's a terrible hack on my part, I know, but... the QTJ extension is going away (and being replaced) soon enough, and, when it leaves, this hideous requirement will quite pleasantly go away with it.

    After that, all matters that are directly Cygwin-related should be taken care of.  However, we're not entirely out of the woods yet—or even close to it.  NetLogo's codebase is a strong mix of Java and Scala (both of which run on the Java Virtual Machine), so, in order to compile the code, you will now need to get a Java Development Kit (JDK) set up on your machine.

**Special Instructions for JDK Setup:**

* For reasons to be explained after this series of bulletpoints, you will need to acquire a very specific version of the JDK: version 1.6.0-26 (which can be downloaded here: http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase6-419409.html#jdk-6u26-oth-JPR)

    * It is highly recommended that you download the JDK that matches your processor's architecture, as the Scala compiler has been known to occasionally go a little crazy when exposed to 32-bit JVMs on 64-bit systems.  So, if your computer has a 32-bit processor, please download the Windows JDK that has a name ending in "i586", and, if your computer has a 64-bit processor, please download the Windows JDK that has a name ending in "x64".

* Also, you ***must*** install this JDK to `\Java\jdk1.6.0_26` (which, on most Windows systems, will simply translate to `C:\Java\jdk1.6.0_26`, and will henceforth be referred to as <code><b>%JAVA%</b></code>).

    * It's easy to miss the part in the Windows Java installer where you specify the installation directory, so keep an eye for it at the bottom of the window on the installer's second screen.

* You'll also need to get some environment variables set up through Windows (after which, any open Cygwin windows will need to be closed and reopened, so that the environment variables can propagate into Cygwin).  To open the environment variable editor, go to **Start Menu/Windows Orb** => **Control Panel** => **System** => **Advanced** => **Environment Variables** (those directions may vary slightly from one version of Windows to another).

    * Append <code>;<b>%JAVA%</b>\lib</code> to the `PATH` variable.

    * Create/set your `JAVA_HOME` with the value of <code><b>%JAVA%</b></code>

    Alright.  Java should now be all set to go with the NetLogo build.  ***But why was it necessary that we do such a specific installation of the JDK?***  Well... for one, we need to ensure that people building NetLogo are building it against an acceptable version of Java.  We don't currently support Java 7, but, right now, we _do_ use Java 5 API calls and plan to start using Java 6 very soon, so requiring _some_ version of Java 6 JDK is certainly the logical choice there.

     Secondly, things are just a lot friendlier if your Java's install location doesn't contain spaces, so that's why the instructions require the JDK at `C:\Java\jdk1.6.0_26` and not `C:\Program Files\Java\jdk1.6.0_26` or `C:\Program Files (x86)\Java\jdk1.6.0_26` (which are the **architecture-dependent** defaults on Windows).

     Thirdly... the build script actually requires that we know where the Java installation is on any given computer, and I put mine on my Windows machine at that location, so... for now, yours will also have be located there.  There is certainly a capacity to improve this process in the future, but, until someone convinces me of a need for change, it would be better to focus on more pressing issues for the time being.  If you come up with a superior way of doing things or—better yet!—_implement_ one, I would likely be open to integrating it in the build system.  Until then, this strikes me as... sufficient enough.

**Additional Information and Advice:**

* You're now ready to follow the **Quick Start** instructions from the top of this page.  When doing so, ensure that the directory that you are cloning the NetLogo code into **does not contain spaces**.  Between the the Bourne shell (`bash`), the NetLogo build system, and the Cygwin utilities for converting paths from Windows style to Unix style, overall, they just don't seem to play nice together with spaces.  Again, if someone can find a way to make paths with spaces work, that would be welcome and great, but, at the moment, it does not appear to be a pressing matter.  Instead, just clone the NetLogo repo into a path like `/cygdrive/C/NetLogo-Devel/` or any other path that doesn't contain spaces.

* When running the build—in particular, when running `bin/sbt`—it's very possible that you will run into memory issues.  Currently, the `bin/sbt` script sets the max Java heap size (`-Xmx`) to be 1350MB.  That is a very touchy number, though.

    * On a 64-bit Windows 7 install on a machine with 8GB of RAM, it works well, but going so much as 50MB higher will cause it to be unable to set aside enough contiguous space in memory to launch the Java process.  On the other hand, going so much as 100MB lower than that will cause the `org.nlogo.headless.TestChecksums` test in `bin/sbt`'s `test-slow` action to fail (due to running out of heap space).

    * Unfortunately, when trying to run `bin/sbt` on a 32-bit Windows XP virtual machine that was allocated 5GB—but, of course, can only address 4GB of RAM, due to being 32-bit—I found that it was (unsurprisingly) unable to launch `bin/sbt` with the original 1350MB of max heap space.  Obviously, less memory must be consumed in that case, but accomplishing that can actually be somewhat tricky, since Scala—which, again, runs on alongside the Java code on the JVM—really enjoys consuming lots of memory, so setting the max heap size down _too low_ can also cause severe problems for you by choking out Scala.  Instead, I was able to get my Windows XP virtual machine running with by setting `XMX=-Xmx1024m`, but, naturally, the aforementioned test fails every time that the build is run on that VM.

    * So... the point here is this: if you have 8GB of addressable memory or more, you should be fine with the current settings that are in use.  If you don't, you might want to edit the `bin/sbt` file and lower the number in the `XMX` variable that resides in the Cygwin-specific block of variables.  However, when doing so, you'll have to be careful not to set it too low, because, by clocking it down, you risk `org.nlogo.headless.TestChecksums` failing (which is semi-acceptable) and Scala being unable to run (which is not at all acceptable).  If you have a very low amount of addressable memory—like 2GB or less—you may very well be entirely incapable of running the NetLogo build on your machine.

* Next, please—for the sake of all that is so much as semi-good in the universe—***please*** configure your Windows system to do two particular things in the Unix way.  Namely, the two great evils of Windows that vigorously disperses in the form of an unstoppable, unbearable, super-mega-intergalactic corruption (for non-Windows users) are filemode changes and the use of Windows line endings.

    * **Line endings:** On Windows, lines of text are terminated by "\r\n" strings.  Most other modern OSes simply use '\n' characters as their line endings.  Mixed line ending styles can cause problems with string equality, regex matching, and execution of scripts through Cygwin and other Unix-like systems, since non-Windows systems will find unexpected '\r' characters and won't know what to do with them.  To remedy this problem, you are strongly encouraged to set your text editor(s) to use Unix line endings.  ***Most importantly***, though, you should run the Git command `git config --global core.autocrlf true`.  This will cause Git to basically convert all line endings added by your commits into being Unix line endings.

<dl><dd><dl><dd><dl><dd><dl><dd>In and of itself, that will keep your digital microbes from spreading to others, but it's also important that you change your editor(s) (as mentioned above), because, otherwise, each of your commits will spam you with reports from Git about how it is ignoring your those utterly uncouth Windows line endings of yours, and, on top of that, editing a Cygwin script will end up adding '\r' characters to it, which will result in script failures and notices along the lines of " '\r' is not a valid command".  If you encounter this problem, though, it <i>is</i> actually quite easy to fix; simply type <code>dos2unix &lt;name of file&gt;</code> into Cygwin, and a built-in script will be run to convert your file into a Unix-compatible form—but the problem is best solved preemptively by just fixing your editor(s) beforehand.</dl></dl></dl></dl>

<dl><dd><dl><dd><ul><li><b>Filemodes:</b> On Unix-like systems, files and directories have a permissioning system that determines who can and cannot do any given permutation of {read, write, execute}.  Cygwin tries to emulate this behavior on Windows, but Windows has an <s>tendency</s> insistency of setting the "execute bits" of a file every time that it is saved.  Consequently, saving a file on Windows and committing it to the main repo will result in that file being considered executable for all of the people on Unix-like systems who pull down your changes—even if that file <i>isn't</i> supposed to be executable.  Unfortunately, solving this problem isn't pleasant for us.  If you decide to use Git through MSYSGit (which is the Windows version of Git), you can simply run the command <code>git config --global core.filemode false</code> through MSysGit to solve it.  This works because Git will check the global `core.filemode` setting "when appropriate", and it <i>is</i> appropriate to do so on Windows.</ul></dl></dl>

<dl><dd><dl><dd><dl><dd><dl><dd>Unfortunately, when Git is run through Cygwin, and Git never deems it "appropriate" to check the global <code>core.filemode</code> setting, so that global setting is entirely ignored by Git on Cygwin.  Additionally, all of the repositories are created and cloned with their <code>core.filemode</code> set to <code>true</code>.  With the global setting is ignored and the local repositories initializing with undesirable settings for us, it seems that the activated execute bits will most certainly go forth and disperse themselves across the universe like an ever-vicarious plague of doom.  But, no!  There <i>is</i> a solution!  To effectively avoid this digital epidemic of grandiose, interstellar proportions, the <i>real</i> solution, if you're running Git through Cygwin, is to run the following commands from the root NetLogo repository directory (where <code>nightly.sh</code> is located):

<p><code>git config core.filemode false</code> (to ignore filemodes for the main code)
<code>git submodule foreach git config core.filemode false</code> (to ignore filemodes in the submodules).

<p>Additionally, any time you decide to create a new repository or clone a repository with intentions of pushing changes to the main codebase, you must ensure that you run the necessary <code>git config core.filemode false</code> command(s) inside the repository in order to prevent further propagation of the wicked pathogenic execute bit corruption.</dl></dl></dl></dl>

* Lastly, don't be surprised if you see the test `HubNet-KickClient2` from `org.nlogo.headless.TestCommands` fail.  That test is somewhat over-sensitive and should probably be relaxed a bit at some point in the future.  If your build fails as a result of just that test, you can probably just run `bin/sbt pmd` for an automated code review, and, if all else went well, consider your build a success.

### Tools

You'll need a Java 6 JDK, GNU Make, and a Git client.

You don't need to install Scala or SBT.  The build will pull them down for you and use them, without installing them systemwide.

## Java version

We still support Java 5. Be careful not to use API calls or language features from Java 6 or 7. If you can, configure your development environment to help you.

Increasing the minimum Java version to 6 for NetLogo 5.1 is a possibility. Mac OS X 10.6 is the oldest Mac OS to have a usable Java 6, so we'd be dropping support for 10.4 and 10.5.

## Scala version

We use Scala 2.9.1.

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
