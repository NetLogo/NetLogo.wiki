## A Note from Jason

Since there was approximately 0 discussion about building on Windows in 2014, and very little discussion about it overall since I started here in 2012, I'm declaring this page obsolete.  No one maintains the Windows build or this page, and hardly anyone **ever** inquires.

I tried doing NetLogo work on Windows for about a year, and it was just too much of a hassle (for many reasons that I won't get into here), so I abandoned it.  If you feel that you would like to do NetLogo development work on Windows, I encourage you to abandon that idea, as well, and simply try it on a Unix-based system (e.g. Linux, Mac OS).  Even a Linux virtual machine would serve you better (in my opinion) than would battling with Windows development tools.

(this is a supplement to the [[Building]] page)

### _Since no one on the core NetLogo development team uses Windows for their development work, we make no guarantees that the functionality actually works at any given time._  It did work for at least some portion of 2012, but, as of February 18th, 2014, it does not.  Issues are usually easily fixed (mild scripting changes, `cygpath` usages), and pull requests that keep it operational are certainly welcome.

## Background

Overall, the process of getting NetLogo building on Windows isn't pretty; Windows is a few fluffy clouds short of being a development dream world (to say the least), so there's a copious amount of hoop-jumping that must be done in order to get the build running properly on Windows.  Fortunately for you, most of the work has already been done for you, and all that remains is following these instructions (which, admittedly, are pretty lengthy).

The first obstacle that needs to be overcome is Windows' lack of a nice POSIX layer, which is what has primarily held the Windows build back in the past, since much of the NetLogo build system relies upon common utilities that were made for POSIX-compliant/Unix-like operating systems (of which Windows is not one).  In order to remedy this problem, it is suggested that you build on Windows by using Cygwin, which is a POSIX layer for Windows (`setup.exe` for Cygwin can be acquired at http://cygwin.com/install.html).

## Special Instructions for Cygwin Setup

* In choosing an install directory for Cygwin, you are free to install it where ever you would like.  Regardless of what you choose, throughout the rest of these instructions, your Cygwin installation directory—which usually defaults to `C:\cygwin`—will be referred to as <code><b>%CYGWIN%</b></code>.

* When running Cygwin's `setup.exe`, you will be presented with a large list of extra packages that you can choose to install.  At the very least, ensure that you select these packages:

    * _git_ - For the initial cloning of the code repository; for version control of any commits/local code updates that you do; to be used by the build system for keeping things up to date; to be used diagnostically by some tests

    * _make_ - For interpreting makefiles (which some extensions are still built with)

    * _python_ - For running some of the scripts that go off during the build

    * _curl_ - For dynamically retrieving required files for the build from the internet

    These are the packages that are absolutely necessary for running the full NetLogo build, but feel free to download any others that strike you as interesting for any particular reason.

* You must now create the directory <code><b>%CYGWIN%</b>\System\Library\Java\Extensions</code>, acquire a copy of `QTJava.zip` from a QuickTime installation, and place it into the aforementioned directory.

    * ***WHAT IS THIS?!***  This is something that is necessary for the build on NetLogo's `5.x` branch to succeed, due to `QTJava.zip` being required by the QTJ extension—though, the QTJ extension isn't used on the `core` branch, so, if you're _really_ opposed to this hack, you can certainly work on the `core` branch, instead.  The root of this problem is that we—Northwestern University—are not allowed to distribute QuickTime, as per Apple's licensing terms on it.  As a result of us not being able to distribute it ourselves (and, thus, being unable to ensure that the file is available at a location we're aware of on all platforms), the extension currently looks for the `QTJava.zip` file in its standard installation directory on Mac OS (which is `/System/Library/Java/Extensions`).  Through Cygwin on a Windows machine, that directory from Windows' perspective is actually <code><b>%CYGWIN%</b>\System\Library\Java\Extensions</code>, so that's where the file should go in order to satisfy the QTJ extension.  Yes, indeed, it's a terrible hack on my part, I know, but... the QTJ extension is going away (and being replaced) soon enough, and, when it leaves, this hideous requirement will quite pleasantly go away with it.

    After that, all matters that are directly Cygwin-related should be taken care of.  However, we're not entirely out of the woods yet—or even close to it.  NetLogo's codebase is a strong mix of Java and Scala (both of which run on the Java Virtual Machine), so, in order to compile the code, you will now need to get a Java Development Kit (JDK) set up on your machine.

## Special Instructions for JDK Setup

* For reasons to be explained after this series of bulletpoints, you will need to acquire a very specific version of the JDK: version 1.6.0-31 (which can be downloaded [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u31-download-1501634.html))

    * It is highly recommended that you download the JDK that matches your processor's architecture, as the Scala compiler has been known to occasionally go a little crazy when exposed to 32-bit JVMs on 64-bit systems.  So, if your computer has a 32-bit processor, please download the Windows JDK that has a name ending in "i586", and, if your computer has a 64-bit processor, please download the Windows JDK that has a name ending in "x64".

* Also, you ***must*** install this JDK to `\Java\jdk1.6.0_31` (which, on most Windows systems, will simply translate to `C:\Java\jdk1.6.0_31`, and will henceforth be referred to as <code><b>%JAVA%</b></code>).

    * It's easy to miss the part in the Windows Java installer where you specify the installation directory, so keep an eye for it at the bottom of the window on the installer's second screen.

* You'll also need to get some environment variables set up through Windows (after which, any open Cygwin windows will need to be closed and reopened, so that the environment variables can propagate into Cygwin).  To open the environment variable editor, go to **Start Menu/Windows Orb** => **Control Panel** => **System** => **Advanced** => **Environment Variables** (those directions may vary slightly from one version of Windows to another).

    * Append <code>;<b>%JAVA%</b>\bin</code> to the `PATH` variable.

    * Create/set your `JAVA_HOME` with the value of <code><b>%JAVA%</b></code>

    Alright.  Java should now be all set to go with the NetLogo build.  ***But why was it necessary that we do such a specific installation of the JDK?***  Well... for one, we need to ensure that people building NetLogo are building it against an acceptable version of Java.  We don't currently support Java 7, but, right now, we _do_ use Java 5 API calls and plan to start using Java 6 very soon, so requiring _some_ version of Java 6 JDK is certainly the logical choice there.

     Secondly, things are just a lot friendlier if your Java's install location doesn't contain spaces, so that's why the instructions require the JDK at `C:\Java\jdk1.6.0_31` and not `C:\Program Files\Java\jdk1.6.0_31` or `C:\Program Files (x86)\Java\jdk1.6.0_31` (which are the **architecture-dependent** defaults on Windows).

     Thirdly... the build script actually requires that we know where the Java installation is on any given computer, and I put mine on my Windows machine at that location, so... for now, yours will also have be located there.  There is certainly a capacity to improve this process in the future, but, until someone convinces me of a need for change, it would be better to focus on more pressing issues for the time being.  If you come up with a superior way of doing things or—better yet!—_implement_ one, I would likely be open to integrating it in the build system.  Until then, this strikes me as... sufficient enough.

## Additional Information and Advice

* After getting everything all set up for use by running the `nightly.sh` script in the root directory of the project, you will then be ready to follow the "quick start" instructions at [[Building]].  When doing so, ensure that the directory that you are cloning the NetLogo code into **does not contain spaces**.  Between the the Bourne shell (`bash`), the NetLogo build system, and the Cygwin utilities for converting paths from Windows style to Unix style, overall, they just don't seem to play nice together with spaces.  Again, if someone can find a way to make paths with spaces work, that would be welcome and great, but, at the moment, it does not appear to be a pressing matter.  Instead, just clone the NetLogo repo into a path like `/cygdrive/C/NetLogo-Devel/` or any other path that doesn't contain spaces.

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
