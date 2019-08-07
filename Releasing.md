Here's how to build NetLogo release bundles.

Some of this information is usable by anyone. Some of it only applies to developers at Northwestern doing official CCL-sanctioned releases.

As you work through these instructions, look for things which could be more fully automated — and automate them!

## Prerequisites

The `.dmg`-building stuff is Mac-only, so you must be on Mac OS X 10.10+.  In order to sign the applications to get past Gatekeeper or into the App Store, you'll also need the proper signing certificates.  If you can't find anyone who has the certificates you need, get in touch with Rodolfo Vieira or Harlan Wallach at NUAMPS (hint: the certificate you get _must_ be a "Developer ID Application" certificate in order to work).

The release build process is currently split into three steps:
1. A full build of NetLogo and various components which can be done on any machine
2. OS-specific packager generation which *must* be done on the target OS
3. The NetLogo page generator and uploader, which can be done on any OS

### General dependencies

* `javapackager`: included with the JDK. Mac-specific packaging assumes it is the one at `JAVA_HOME`. On Windows, you will be prompted with `packageWindowsAggregate` to select which version of `javapackager` you use, this can be different than the version of java you compiled NetLogo with, but should be the same for both 32 and 64-bit and should be the same version as Mac and Linux.
* `wkhtmltopdf`: must be in your path. Used to build the PDF version of the NetLogo manual. [Installation information](http://wkhtmltopdf.org/downloads.html).

### Building for Windows

The windows build has been tested on Windows 10, but will probably work on other Windows platforms as well.
To run the Windows packaging task, you will need to install the [WiX toolset](http://wixtoolset.org/). The build has been tested to use WiX 3.10, but would probably work with 3.11 (and future 3.x versions).
You will also need the JDK appropriate for the architecture and version of java for which you plan to build.
You will be prompted for the version of `javapackager` to use, so the command you use will look something like `dist/packageWinAggregate 1.8.0_74-32`.
The number after the space and before the hyphen is the jdk version, the number after the hyphen is the architecture.
When building a release, you should build both 32 and 64-bit packages.

### Building for Mac OS X

You will need the XCode command line tools for codesigning.

### Building for Linux

The build uses the `alternatives` system to find the available versions of `javapackager`. Ensure any jdk you install makes `javapackager` available when running `update-alternatives --list javapackager`.
You will be prompted for the version of `javapackager` to use, so the command you use will look something like
`dist/packageLinuxAggregate 1.8.0_74-32`. The number after the space and before the hyphen is the jdk version, the number after the hyphen is the architecture.
When building a release, you should build both 32 and 64-bit packages.

### Building everything

The current setup assumes that the entire build lives in one directory.
This is actually quite tricky when you consider that there are three operating systems the build must run under.
It isn't a problem to build under just one OS, but if you would like to build for all three at once, the easiest approach is to use virtual machines with shared/networked folders.
Robert uses Virtualbox with Windows 10 and Ubuntu running on a Mac OS X host as a build platform.
Similar approaches are recommended if you don't have three computers laying around.
As of 2017, Robert recommend using NFS to share files between Mac OS and Linux as it's much faster than Virtualbox shared folders.

See the [[releasing Linux VM setup]] page for more info on configuring shared folders and the JDK on a Linux VM for NetLogo packaging purposes.

## Preparing

### Writing release bullets

If this is for public release, construct the base release notes from GitHub Issues / Pull Requests. If you like, you may be able to use the `bin/issues.scala` script. We maintain a private [release notes repository](https://github.com/NetLogo/ccl-devel-internal/wiki/) with a wiki page maintaining historical release notes. Copy one of those and add bullets to get a draft of the release announcement that will be negotiated with Uri.

<b><u>Note</u></b>: Leveraging `bin/issues.scala` depends on having issues that are complete and accurate. Developers are very strongly encouraged to make a ticket for every bullet-worthy change, associated with the right milestone, so this method of writing release bullets will work.

Then, add any changes to the Models Library. You can probably get the Model Czar to supply you with this information.

Also add the release notes to `docs/versions.md`. For a long time, we only listed the most significant changes, since roughly 6.0 we've listed all changes. Prior to 6.0, we listed all the gory details in the wiki, since then we've just included them in the User Manual.

### Bundling a Newer Java

Decide if you need to upgrade the bundled Java. Consult http://www.oracle.com/technetwork/java/javase/8all-relnotes-2226344.html for details on Java 8 updates. Upgrades should be UI-tested on all platforms. A Java release may introduce new UI bugs (this has happened on Mac) or it may remove previously buggy behavior that had been worked around. You may also find it helpful to look through differences in the openjdk and javafx mercurial repositories as the Java release notes have not always included all changes in the repositories.

If it's upgrade time, ensure you install identical JDK versions across all build machines. On Linux and Windows you should install both 32-bit and 64-bit JDKs.

### NetLogo Web Export Page

NetLogo desktop includes [a standalone version of the NetLogo Web simulation page](https://github.com/NetLogo/NetLogo/blob/hexy/netlogo-gui/resources/system/net-logo-web.html).  This needs to be periodically re-updated to include the latest work on NetLogo Web.  To update:

- Browse to http://www.netlogoweb.org/web, then click the HTML export button to get a static copy of the page.
- Rename and replace the existing `net-logo-web.html` file in the NetLogo repository
- Open the file, find the `<script>` element with `id="nlogo-code"`.
- Delete and replace the empty model code that was inserted into the the element with a couple of special tags, like so:  `<script type="text/nlogo" id="nlogo-code" data-filename="<NetLogoModelName />"><NetLogoModel /></script>`
- Test it out with `File > Save As NetLogo Web...` from the GUI.

### Model previews

This step can be skipped if it's not a real release.

To build all of the model previews—it takes a while!—run `./sbt netlogo/allPreviews`.

__Look carefully for any preview-generation attempt that might throw an exception—especially in a recently overhauled model.__  If you find yourself confused about a preview problem, see [here](https://github.com/NetLogo/NetLogo/wiki/Preparing-the-Models-Library-for-release#make-sure-each-model-has-a-suitable-preview-image).

### Version number and copyrights

If needed, update the version number and build date in the appropriate `version.txt` file. For any serious release, the date should be of format `<month> <day of month>, <year>` (i.e. `Octember 42, 2525`).  For internal test releases, it's good to give the version name `<version number>-RC<release candidate number>` (i.e. `5.6.3-RC27`). For non-serious builds, simply put `INTERIM DEVEL BUILD` as the date.

For any externally released builds, you will also want to update version numbers in `build.sbt` and `project/Build.scala`, as well setting `isSnapshot` to false. For major releases, you will also want to update Mathematica Link to reflect the version number of NetLogo being released.

[Here is a sample version update commit](https://github.com/NetLogo/NetLogo/commit/bbdb2479257efd37921a1e1d400f2e40c2618f06) for reference.  Note that it sets the version snapshot values to false in `build.sbt`.  This is for release purposes only, and the snapshot should be [reset immediately after the build and package are complete](https://github.com/NetLogo/NetLogo/commit/7d3e2a1e128f43c122c6e6551b020a727a77cf0c).

If you plan to do a Windows build, UUIDs will be added for your version number on Windows. These are non-secret and should be checked into GitHub for builds that go out to more than a few users.

If needed, update the copyright year in `resources/system/about.txt`. If the year changed, it's also an opportune time to make sure all source files have the GitHub link at the top. (This should be automated, but presently isn't.)

If you're updating a minor version (6.0 to 6.1), also consider these updates:

- If the major or minor version number has changed, update the transition guide URL (stored under key  `file.open.transitionGuide.url` in GUI_Strings). Note this doesn't need to track the complete specific version number either.
- Consider updating the version compatibility tests in `org.nlogo.api.VersionTests`.  Here is [an example commit](https://github.com/NetLogo/NetLogo/commit/46b87594ecef16ea18f4ac9de42eb46db53c7b92) with minor version test changes.  Potentially these tests could be completely automated to handle these minor (and major) version updates.

If you're updating a major version (6.1 to 7.0), also consider these updates:

- Check all deprecated API functions and remove them entirely.  Make sure to document these removals in the appropriate wiki locations, like the [[Controlling API]] and the [[Extensions API]].

Update `docs/versions.md` (and consider: if the release is on a branch, do other branches need to be updated as well?).

Update `docs/requirements.md` if system requirements have changed.

### Release announcement

These are copied from previous release announcements with version numbers changed and release bullets replaced.  A mild negotiation/approval process regarding this announcement will occur between Uri and the release manager.

For prereleases, don't forget to list all known issues (that is, known regressions) in every release announcement, even if we already mentioned them in the previous announcement; if stuff that people would ordinarily expect to work is broken, normally we remind them about it in every release.

### Other preparation

Do a trial run of `dist/buildNetLogo` and as many platform-specific installers as you have time for, just to make sure something doesn't fail. This helps avoid nasty surprises later when you might be in a hurry.

Make sure any uncommitted changes have been committed and pushed (`git status`).

### Extensions

`bundled-libraries.conf` needs to be updated to list *all* bundled libraries and their latest version numbers.

If you are publishing a version of NetLogo with a new minor version (e.g. following up NetLogo 6.1.8 with NetLogo 6.2.0), ensure that the respective (e.g. 6.2) branch exists in the NetLogo/NetLogo-Libraries repository.  If it doesn't, the Extension Manager will break.  You must also update the `libraries.conf` file in that repository so that all of the `downloadURL` values point to files on the new branch.

The location of the `libraries.conf` file is controlled by [a config file on the CCL server](https://ccl.northwestern.edu/netlogo/config/libraries-location.conf) that can be updated without a full re-release of the NetLogo desktop package.

### Checks

```text
As you work through these instructions, look for things which
could be automated -- and automate them!

The double-asterisk (**) syntax used throughout requires zsh.

===
critical checks, never to be skipped for any external release:
===

- did `sbt test` pass?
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
- Have we regressed on speed since the last release?
  (use "./bin/benches.scala" to check by running overnight)
- Does everything work? even extras like shapes editor,
  BehaviorSpace, system dynamics modeler, 3D, sound...
- build the jars (use `sbt package`)

other:
- newer Log4j, JOGL, asm, PicoContainer, others?
```

## Building

**Did you update `bundled-libraries.conf` with any extension version changes?**

You may want to do a fresh checkout instead of using an old one.  Use `git log` to make sure any recent changes you made are there.

Open `./sbt`.

Run `dist/buildNetLogo`.

On Mac, run `dist/packageMacAggregate`.

Exit SBT on mac, open the Windows VM.

On Windows, open sbt.

run `;dist/packageWinAggregate <java-version>-32;dist/packageWinAggregate <java-version>-64`

Close Windows SBT, open Linux VM

run `;dist/packageLinuxAggregate <java-version>-32;dist/packageLinuxAggregate <java-version>-64`

Where `<java-version>` is something like `1.8.0_202`, depending on which JDK you are targeting.

Close Linux SBT, open Mac SBT

Check-in the generated windows ".properties" file.

Check-in the modified models library.

run `dist/generateLocalWebsite`

run `dist/buildDownloadPages`

run `dist/uploadWebsite`

If the permissions on the server don't come out right:

 * `ssh ccl.northwestern.edu chmod -R go+rX /usr/local/www/netlogo/<version>`
 * `ssh ccl.northwestern.edu chgrp -R apache /usr/local/www/netlogo/<version>`

## Tagging

Tag the release in git—even release candidates.
```bash
git tag <version> # don't prefix a `v`, just use the number
git push origin <root> --tags # root being your current branch
```

If you don't feel the release is ready to tag, send yourself an email reminder or something.  It's super super easy to forget later.  It's such a trivial thing to do, though, that you should probably just do it right away, and, if you mess up, just tag the next build as a new release candidate.

## Testing

Does Gatekeeper refuse the apps when in "App Store only" mode and accept them in the other mode?

Are the version number (twice) and build date right in the readme?

Is the version number right in the app about box, in the HTML doc, in the PDF doc?

Can the doc be opened from the Help menu in the app? With F1?

Are all the changes that the release announcement claims are there actually there?

Are the right models included? Are recent model changes included? Are models properly cross-referenced (Altruism is a good one to check)?

Does the Extension Manager work?  Does it display a list of extensions?  Can you download and use new extensions?

Do all extensions work? Especially the ones that use extra jars and/or native libraries, such as `sound`, `arduino`?

Does the 3D view work?  does the 3D app work?

Does the system dynamics modeler work?

Does the logging launcher work?

Does BehaviorSpace work?

Does Behaviorsearch work?

On Windows and Mac, after installing, does double clicking a model file open the new version?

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

## Release Artifacts

**DID YOU TAG THE RELEASE YET?**

Publish by using `./sbt ';parserJS/publish;parserJVM/publish;netlogo/publish;headless/publish'`. Ensure that the tagged version is the version published. Releases after this point must be published under a different version number (I've used "-mk2" for that before, when a release has required last-minute fixes). If you publish before you meant to, Bintray *does* let you delete the artifact.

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

Update wikipedia with the latest version number and date.

**DID YOU TAG THE RELEASE YET?**
