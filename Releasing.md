Here's how to build NetLogo release bundles.

Some of this information is usable by anyone. Some of it only applies to developers at Northwestern doing official CCL-sanctioned releases.

As you work through these instructions, look for things which could be more fully automated — and automate them!

## Prerequisites

The `.dmg`-building stuff is Mac-only, so you must be on Mac OS X 10.10+.  In order to sign the applications to get past Gatekeeper or into the App Store, you'll also need the proper signing certificates.  Jason and Robert are the current proprietors of the necessary provisioning profile and password.  If Jason and Robert abruptly die and you don't know where to get the necessary certificate, get in touch with Rodolfo Vieira or Harlan Wallach at NUAMPS (hint: the certificate you get _must_ be a "Developer ID Application" certificate in order to work).

The release build process is currently split into three steps:
1. A full build of NetLogo and various components which can be done on any machine
2. OS-specific packager generation which *must* be done on the target OS
3. The NetLogo page generator and uploader, which can be done on any OS

### General dependencies

* `javapackager`: included with the JDK. Mac-specific packaging assumes it is the one at `JAVA_HOME`. On Windows, you will be prompted with `packageWindowsAggregate` to select which version of `javapackager` you use, this can be different than the version of java you compiled NetLogo with, but should be the same for both 32 and 64-bit and should be the same version as Mac and Linux.
* `pandoc`: must be in your path. Tested using the mac version, but would probably work on Windows as well, provided it was on the path. [Installation information](http://pandoc.org/installing.html)
* `wkhtmltopdf`: must be in your path. Used to build the PDF version of the NetLogo manual. [Installation information](http://wkhtmltopdf.org/downloads.html).

### Building for Windows

The windows build has been tested on Windows 7, but will probably work on other Windows platforms as well.
To run the Windows packaging task, you will need to install the [WiX toolset](http://wixtoolset.org/). The build has been tested to use WiX 3.10, but would probably work with 3.11.
You will also need the JDK appropriate for the architecture and version of java for which you plan to build.
You will be prompted for the version of `javapackager` to use, so the command you use will look something like:


### Building for Mac OS X

You will need the XCode command line tools for codesigning.

### Building for Linux

The build uses the `alternatives` system to find the available versions of `javapackager`. Ensure any jdk you install makes `javapackager` available when running `update-alternatives --list javapackager`.

## Preparing

### Writing release bullets

If this is for public release, construct the release notes from GitHub Issues by running the `bin/issues.scala` script. Add them to [[Release notes]].  It's wise to use [[Release Notes]] as a basis for the release announcement that will be negotiated with Uri.

<b><u>Note</u></b>: Leveraging `bin/issues.scala` depends on having issues that are complete and accurate. Developers are very strongly encouraged to make a ticket for every bullet-worthy change, associated with the right milestone, so this method of writing release bullets will work.

Then, add any changes to the Models Library. You can probably get the Model Czar to supply you with this information.

Also add the release notes to `docs/versions.html`, but only include the most significant changes. It's sufficient to have all the gory details in the wiki; they don't need to be in the User Manual too. For bugs, a simple `various bugfixes` is usually enough here.

### Bundling a newer Java

Decide if you need to upgrade the bundled Java for Windows users—you probably do, unless you know that the latest version of Java will not help, or will make things worse.  Consult http://java.sun.com/javase/6/webnotes/ReleaseNotes.html for details on Java 6 updates. (At some point in the not too distant future we should start bundling Java 7 instead—probably not until NetLogo 6.0.)

If it's upgrade time, make a new bundle using Install4j __on a Windows machine__ (Project -> Create JRE Bundles).  (The option won't be there in the Mac version of Install4J.) In order to make a VM pack with Install4J, you must first install onto your machine the JDK that you want to bundle. Make sure that it's the `x86` JDK, for maximum compatibility (for as long as we continue to support 32-bit Windows, at least). Remember to install the JDK—not just the JRE—so can you get the server VM.  When Install4J prompts you for a "Custom bundle id", enter "server".

When you update the VM pack, you need to make it available on the ccl server under `http://ccl.northwestern.edu/devel/` and update the JRE URL in `release.sh` to point to it.

### Model previews

This step can be skipped if it's not a real release.

To build all of the model previews—it takes a while!—run `./sbt all-previews`.

__Look carefully for any preview-generation attempt that might throw an exception—especially in a recently overhauled model.__  If you find yourself confused about a preview problem, see [here](https://github.com/NetLogo/NetLogo/wiki/Preparing-the-Models-Library-for-release#make-sure-each-model-has-a-suitable-preview-image).

### Version number and copyrights

If needed, update the version number and build date in `resources/system/version.txt`. For any serious release, the date should be of format `<month> <day of month>, <year>` (i.e. `Octember 42, 2525`).  For internal test releases, it's good to give the version name `<version number>-RC<release candidate number>` (i.e. `5.6.3-RC27`).  For non-serious builds, simply put `INTERIM DEVEL BUILD` as the date.

Consider updating the version compatibility tests in `org.nlogo.api.VersionTests`.  (Also consider not updating them.)

If needed, update the copyright year in `src/main/org/nlogo/app/AboutWindow.java`, `dist/readme.txt`, `docs/copyright.html`, and `resources/system/about.txt`.  If the year changed, it's also an opportune time to make sure all source files have the copyright and GitHub link at the top. (This should be automated, but presently isn't.)

Update the version number in `docs/mathematica.html` (this doesn't need to track the specific version number, so e.g. 5.0, 5.0.1, 5.0beta1, etc all should use a URL that just says 5.0).

Update the transition guide URL in `src/main/org/nlogo/window/ModelLoader.scala` (this doesn't need to track the complete specific version number either).

Update `docs/versions.html` (and consider: if the release is on a branch, do other branches need to be updated as well?).

Update `docs/requirements.html` if system requirements have changed.

### Release announcement

These are copied from previous release announcements with version numbers changed and release bullets replaced.  A mild negotiation/approval process regarding this announcement will occur between Uri and the release manager.

For prereleases, don't forget to list all known issues (that is, known regressions) in every release announcement, even if we already mentioned them in the previous announcement; if stuff that people would ordinarily expect to work is broken, normally we remind them about it in every release.

### Other preparation

Do a trial run of `bin/release.sh` now, including Windows installers if possible, just to make sure something doesn't fail. This helps avoid nasty surprises later when you might be in a hurry.
 
Make sure any uncommitted changes have been committed and pushed (`git status`).

### Checks

```text
As you work through these instructions, look for things which
could be automated -- and automate them!

The double-asterisk (**) syntax used throughout requires zsh.

===
critical checks, never to be skipped for any external release:
===

- did nightly.sh pass?
- run tests:
  - `./nightly.sh` on a Mac
  - `./nightly.sh` on Windows
  - (ok to skip Linux if Bitten passed)
- add new team members if any to resources/system/about.txt
- think: are there any legal issues around the release?  e.g. any
  new third party software? any updated third party software whose
  legal info might have changed? If you add something it goes in 3
  places readme, about box, and copyright.html

===
the rest of these checks are less critical and can often be
skipped for non-high-stakes, non-public releases
===

checks on code:
- check that any classes that have serial version IDs have had
  those IDs changed if the classes have changed in ways that
  break serialization (note that you must check all superclasses
  as well)
  grep serialVersionUID src/**/*.java
- run bin/findbadmath.scala to see if any java files aren't
  doing strict floating point
- run bin/findbadsource.scala to find various problems with Scala
  and Java source files
- if you're really feeling ambitious, then
  in Eclipse, turn on more compiler warnings, then see if any of
  them catch stuff
- if any of the above checks failed & you fixed it, return
  to the top of the list and run them all again to make sure
  your fixes didn't cause new problems

checks on docs:
- bin/findundocumentedprims.py
- bin/spellcheckdocs.scala
  (make false positives go away by adding to dist/docwords.txt)
- bin/tidydocs.scala
- make sure we don't use &[rl][sd]quo; or &[mn]dash; because they
  won't show up in the PDF (I guess it's htmldoc's fault?)
  grep squo docs/*.html
  grep dquo docs/*.html
  grep mdash docs/*.html
  grep ndash docs/*.html
- generally make sure the docs are in sync with the software
- check the model count in tutorial1.html ("over 200 models"); also
  see if the list of sections in the Models Library has changed

checks on everything:
- bin/findbadexecutebits.scala
  to see if any execute bits are mis-set.  if it finds any, remove
  the file and re-update.  if that doesn't fix it, then you'll need
  to ssh to the server and fix the execute bits in the repository.
  then locally you'll need to remove the files and re-update; only
  updating isn't enough.

checks on software:
- have we regressed on speed since the last release?
  (use "__bench -1", or "__bench 3" or something if you're in
  a hurry)
- does everything work? even extras like shapes editor,
  BehaviorSpace, system dynamics modeler, 3D, sound...
- build the jars (use `sbt package`);
  check lite jar to make sure it hasn't swollen unreasonably
  in size since the last build (maybe even look at the contents
  to see if there are class files there that shouldn't be there)

other:
- newer Quaqua, Log4j, JOGL, asm, JMF, PicoContainer, others?
```

## Building

You may want to do a fresh checkout instead of using an old one.  Use `git log` to make sure any recent changes you made are there.

If you want the release to work on Java 5 (including Mac OS X 10.5):

 * Merge the relevant branch onto `java5` and continue the build there. see Trac issues #844, #1186
 * As you're building, you may discover some change to something is needed.  If so, to keep the history on your working branch clean, and because you can't directly merge `java5` onto most branches, you might prefer to commit the change to the working branch first, then merge it onto `java5`.  It's also fine to commit to `java5` and `cherry-pick` the commit over to the working branch, as well.

Run `./sbt all`.

Run `bin/release.sh`.

If you had to change NetLogo.install4j, commit the changes, and if you saved it from the Install4J, app make sure to remove Windows line endings so the diffs are clean, and put the @@@ placeholders back in.

`bin/release.sh` prints out the appropriate `rsync` command when it finishes to upload it to `ccl.northwestern.edu`.

If the permissions on the server don't come out right:

 * `ssh ccl.northwestern.edu chmod -R go+rX /usr/local/www/netlogo/5.0.9` (or whatever number)
 * `ssh ccl.northwestern.edu chgrp -R apache /usr/local/www/netlogo/5.0.9` (or whatever number)

## Tagging

Tag the release in git—even release candidates.  `bin/release.sh` prints the commands for this when it completes.

If you don't feel the release is ready to tag, send yourself an email reminder or something.  It's super super easy to forget later.  It's such a trivial thing to do, though, that you should probably just do it right away, and, if you mess up, just tag the next build as a new release candidate.

## Testing

Look at the Windows install log. Were there errors?

Does Gatekeeper refuse the apps when in "App Store only" mode and accept them in the other two modes?

Are the version number (twice) and build date right in the readme?

Is the version number right in the app about box, in the HTML doc, in the PDF doc?

Can the doc be opened from the Help menu in the app? With F1?

Are all the changes that the release announcement claims are there actually there?

Are the right models included? Are recent model changes included? Did the stuff in `bin/release.sh` that crosslists models in multiple folders work?

Do all of the test applets work?  url is e.g. http://ccl.northwestern.edu/netlogo/5.0RC3/applet/

Do all extensions work? Especially the ones that use extra jars and/or native libraries, such as `sound`, `gogo`, `qtj`?

Does the 3D view work?  does the 3D app work?

Does the system dynamics modeler work?

Does the logging launcher work?

Does BehaviorSpace work?

On Windows, after installing, does double clicking a model file open the new version?

If you're building on the 5.x branch, does it work on Java 5, such as on Mac OS X 10.5?  (It'd be nice if we had an easy way to test this.)

## Releasing

on `ccl.northwestern.edu`:

```shell
  cd /usr/local/www/netlogo/5.0.9
  chgrp -R apache . ; chmod -R g=rwX,o=rX .
  cd ..
  rm 5.0  # remove symbolic link -- check first
  ln -s 5.0.9 5.0
```

`grep -R` (or, better yet, `git grep`) for files referencing the previous version of NetLogo and bump there where appropriate.  However, don't blindly delete occurrences of the previous version number; some (such as in `oldversions.html`) are to coexist with the new version number.  Make sure the Models Library and Community Models pages are correct.  Hand-update models/index.cgi with "Added on ...".

Files that probably have an old version number
  * faq.html
  * behaviorspace.html
  * hubnet.html
  * models/model.cgi
  * models/community/model.cgi

In `models/community/model.cgi`, make sure to add or update the case that sets the most up-to-date version of each release (i.e. 3.0 -> 3.0.2).

There's probably a better way to do this stuff.  If so, do it!

## Announcing

**DID YOU TAG THE RELEASE YET?**

Check that the milestone is marked as closed on GitHub, by reassigning any remaining open tickets to a future milestone.

Update the NetLogo pages, including the download forms; be sure to actually grep for the old version number, because if you don't, you're almost certain to miss some.  Also the what's new notice on the Models Library page. The NetLogo website is a git repository, so you can use git commands to see what changes took place when previous versions were released. You can also use git to undo mistakes.

Send the public release announcement to Uri for him to send out.

**DID YOU TAG THE RELEASE YET?**

## After releasing

Bump the version number again in version.txt and change the build date back to `INTERIM DEVEL BUILD`.

Maybe run benchmarks.

Maybe update architecture page, devel requirements page, and others in wiki.

If public, announce on the netlogo account on Twitter.

If Uri made changes to the release announcement when he sent it, see if any corresponding changes need be made at [[Release notes]].

**DID YOU TAG THE RELEASE YET?**
