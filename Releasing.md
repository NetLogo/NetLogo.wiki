Here's how to build NetLogo release bundles.

Some of this information is usable by anyone, some of it only applies to developers at Northwestern doing official CCL-sanctioned releases.

As you work through these instructions, look for things which could be more fully automated — and automate them!

## Prerequisites

You must be on Mac OS X 10.7.  (The dmg-building stuff is Mac-only.)  Well, 10.6 might work.

(A patch that makes the Linux tarball buildable on Linux would be a welcome contribution.)

### Install4j

Building the Windows installer is optional, but to build it, you must have Install4j, a commercial product that costs money.

You can download Install4j from http://www.ej-technologies.com/download/install4j/files.php. The script checks to be sure you have the right version, so run or look at the script to find out which version is currently expected. The release building script expects to find install4j in `/Applications`. The folder can be copied from machine to machine.

A license key, owned by Uri, is in Seth's possession.

### htmldoc

You must have the exact right version of htmldoc in your path. `release.sh` will test for this and complain if it doesn't find it.

If it doesn't find it, then installing it involves either:

1. install Homebrew, then `brew install htmldoc` (at the time of writing, the recipe installs the right version)
1. or, install it from source as follows:
 - go to http://htmldoc.org/software.php
 - download a source tarball
 - untar the tarball
 - from the command line, cd into the untarred source tree, then do:

```
	   ./configure --prefix=/usr/local`
	   make
	   sudo make install
```

If you need to look up htmldoc info on the web, be aware that the same company offers both a commercial version and a free, open source version.  They make the free one a bit hard to find, in an effort to steer you towards the paid version.

## Preparing

### Writing release bullets

If this is for public release, construct the release notes from GitHub issues by running the `bin/issues.scala` script. Add them to [[Release notes]].

Note that this depends on having issues that are complete and accurate. devel folks are extremely strongly encouraged to make a ticket for every bullet-worthy change, associated with the right milestone, so this method of writing release bullets will work.

Then, add any changes to the Models Library.  The issue script won't help you with this. An easy way to see what models are new is to look at the diffs in `legal.txt` in the models repo, and look at the git log in the same repo. The release notes don't need to include every little models tweak, but if a bad bug in an existing model was fixed, that's worth mentioning.

Also add the release to `docs/versions.html`, but only include the most significant changes. It's sufficient to have all the gory details in the wiki, they don't need to be in the User Manual too. For bugs, a simple `various bugfixes` is usually enough.

### Bundling a newer Java

Decide if you need to upgrade the bundled Java for Windows users.  Consult http://java.sun.com/javase/6/webnotes/ReleaseNotes.html for details on Java 6 updates. (At some point we should start bundling Java 7 instead.)

If it's upgrade time, make a new bundle using install4j on a Windows machine (Project -> Create JRE Bundles). The JDK of the target version should be installed before you can make the vm pack, remember to install the JDK not just the jre so you get the server vm.  For "Custom bundle id", enter "server".

Note: when you update the vm pack you need to change the version number in release.sh and make the pack available on
the ccl server under http://ccl.northwestern.edu/devel/.

### Model previews

This step can be skipped if it's not a real release.

To build all of the model previews (it takes a while!), run `bin/sbt all-previews`.

### Version number and copyrights

If needed, update the version number and build date in `resources/system/version.txt` and `project/build.properties`. For a public release the date should be e.g. `Octember 42, 2525`, otherwise put `INTERIM DEVEL BUILD` to avoid confusion between this build and the eventual official build.

Consider updating the version compatibility tests in `org.nlogo.api.VersionTests`.

If needed, update the copyright year in `org/nlogo/app/AboutWindow.java`, `dist/readme.txt`, `docs/copyright.html`, `system/resources/about.txt`, and at the top of all source files.  If the year changed, it's a good time to make sure all source files have the copyright and GitHub link at the top. (This should be automated, but presently isn't.) Bump the version number in the sample manifest in docs/extension.html (should match the version in org.nlogo.api.APIVersion) (note: this really ought to be handled by release.sh; if you have any extra time, make it be so!)

Update the version number in `docs/mathematica.html` (this doesn't need to track the specific version number, so e.g. 4.1, 4.1.1, 4.1beta1, etc all should use a URL  that just says 4.1).

Update the transition guide URL in `ModelLoader.scala` (this doesn't need to track the complete specific version number either).

Update `docs/versions.html` (and consider: if the release is on a branch, does master need to be updated as well?).

Update `docs/requirements.html` if system requirements have changed.

Update the Scala version in `docs/controlling.html`, `docs/extensions.html`, `docs/versions.html`.

### Release announcement

Add the release bullets to [[Release notes]].

Where do bullets come from? If it's not a prerelease (alpha/beta/RC), the change list should be since the last full release, so it'll come from `docs/versions.html`.  if it's a prerelease, then the change list will either be since the last full release, if it's the first beta, otherwise it's since the previous beta.  in the former case the changes come from `docs/versions.html`; in the latter case from the issue associated with the release milestone on GitHub.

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
  - "make integrate" on a Mac
  - "make integrate" on Windows
  - (ok to skip Linux if Bitten passed)
- add new team members if any to resources/system/about.txt
- think: are there any legal issues around the release?  e.g. any
  new third party software? any updated third party software whose
  legal info might have changed? If you add something it goes in 3
  places readme, about box, and copyright.html
- make sure all models have proper entries in legal.txt, by doing a dry run
  of bin/release.sh and making sure the bin/notarize.scala step doesn't
  bomb out.  even if you skip this it'll happen anyway when you really
  build, but you might want to run it now ahead of time just so you
  don't get a nasty surprise later when time may be short.

===
the rest of these checks are less critical and can often be
skipped for non-high-stakes, non-public releases
===

checks on code:
- use "organize imports" in Eclipse
- grep -r FIXMMH src
  grep -r TODO src
  grep -r zzz src
- make sure all removeNotify methods do a thread check if necessary,
  since in an applet context removeNotify won't necessarily be run
  from the event thread, as it normally would
- are there any classes/methods that now need to be explicitly listed in
  proguard/lite.txt or proguard/hubnet.txt?  (or anything
  that no longer needs to be, or shouldn't be, explicitly listed?)
- check that any classes that have serial version IDs have had
  those IDs changed if the classes have changed in ways that
  break serialization (note that you must check all superclasses
  as well)
  grep serialVersionUID src/**/*.java
- change the hubnet server discovery port number?
- run bin/findbadmath.scala to see if any java files aren't
  doing strict floating point
- run bin/findbadsource.scala to find various problems with Scala
  and Java source files
- run bin/findbadcollections.scala to see if any java files
  are using the old outdated collections classes
- if you're really feeling ambitious, then
  in Eclipse, turn on more compiler warnings, then see if any of
  them catch stuff
- if any of the above checks failed & you fixed it, return
  to the top of the list and run them all again to make sure
  your fixes didn't cause new problems

checks on models:
- make sure no models have this comment:
  ;; DOESN'T COMPILE IN CURRENT BUILD
  if any do, fix them so they do compile!
  grep -ri "DOESN'T COMPILE" models
- grep for deprecated prims:
  grep -lrI -- -nowrap models
- are any of the models marked as being created in later versions
  (that we entered into version.txt but then never built)?
  if so, fix (and make sure the model works!)
- do any of the models use secret prims?
  grep -r __\[a-z\] models
- grep the models for non-integer patch sizes and fix them
  (use bin/findbadpatchsizes.scala)
- run bin/findbadshapes.scala to see if any models have empty
  Polygon objects in them
- run bin/findbadwhatisit.scala to find too-long first paragraphs
  of info tabs
- run bin/findtabsinmodels.scala to see if any models have tabs
  characters in them
- run bin/findindentedinfo.scala to see if any models use indentation
  in the info tab (which won't show up in the HTML view)
- run bin/findbadinfoheaders.scala to see if any models have
  nonstandard info tab headers
- run bin/findbadinterfaces.scala to see if any models have
  malformed interface tab sections
- run bin/findbadgraphicswindows.scala to see if any models
  have wrongly sized graphics windows
- don't do "set breed" if you can do hatch-BREED or sprout-BREED
  instead
- run bin/spellcheckmodels.scala to do just that; you can make
  false positives go away by adding words to dist/modelwords.txt
- do any models have any of these mistakes?
  grep -rl Netlogo models
  grep -rl Hubnet models
  grep -rli "model name here" models
  grep -rli "modelnamehere" models
- make sure no models use "show", "type", or "print";
  you can test this by removing _show, _type, and _print from
  resources/system/tokens.txt, then running
  make test1 TEST=headless.TestCompileAll
- make test-checksums  [if Bitten did this already that's fine]
- make test-checksums3d  [if Bitten did this already that's fine]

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
- build the jars (use "make alljars");
  check lite jar to make sure it hasn't swollen unreasonably
  in size since the last build (maybe even look at the contents
  to see if there are class files there that shouldn't be there)

other:
- is there a newer java distribution we can bundle? you can change it
directly in release.sh (we're using the @@@ notation in the install4j
config file)
- newer Quaqua, Log4j, JOGL, asm, JMF, PicoContainer, others?
```

## Building

You may want to do a fresh checkout instead of using an old one.  Use `git log` to make sure any recent changes you made are there.

If you want the release to work on Java 5 (including Mac OS X 10.5):

 * `git fetch`
 * `git checkout java5`
 * `git merge origin/master`
 * and continue the build on the `java5` branch. see Trac issues #844, #1186
 * as you're building, you may discover some change to something is needed. if so, to keep the history on master clean it's best to commit the change to master first, then merge it onto the `java5` branch

For 5.0.x releases, substitute the `5.0.x` branch for `master`.

Run `make`.

Run `bin/release.sh`.

If you had to change NetLogo.install4j, commit the changes, and if you saved it from the Install4J, app make sure to remove Windows line endings so the diffs are clean, and put the @@@ placeholders back in.

`bin/release.sh` prints out the appropriate `rsync` command when it finishes to upload it to `ccl.northwestern.edu`.

If the permissions on the server don't come out right:

 * `ssh ccl.northwestern.edu chmod -R go+rX /usr/local/www/netlogo/4.1.1`
 * `ssh ccl.northwestern.edu chgrp -R web /usr/local/www/netlogo/4.1.1`

## Tagging

Tag the release in git.  `bin/release.sh` prints the commands for this when it completes.

If you don't feel the release is ready to tag, send yourself an email reminder or something.  It's so easy to forget later.

## Testing

Look at the Windows install log. Were there errors?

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

Does it work on Java 5, such as on Mac OS X 10.5?  (It'd be nice if we had an easy way to test this.)

## Releasing

on `ccl.northwestern.edu`:

```shell
  cd /usr/local/www/netlogo/4.1.1
  chgrp -R web . ; chmod -R g=rwX,o=rX .
  cd ..
  rm 3.1  # remove symbolic link -- check first
  ln -s 3.1beta5 3.1
  # following only if needed (only if this is now the main,
  #   official, stable, recommended NetLogo version, not a
  #   beta or anything like that)
  #rm docs
  #ln -s 4.1/docs docs
  emacs download.shtml download.cgi   # update
  emacs index.shtml  #  announce new version
  emacs whatsnew.html
  emacs whatsnew4_0.html
  #grep for the old version number in /usr/local/www/netlogo/*html
  # only if major release
  # put up new extensions -- note that many of the extensions are now
  # included in the download you need not upload or add links to these
  # tarballs, instead, make sure to name which extension are included.
  # Other extensions (currently Speech and Palette, should be put up in
  # the extensions directory and linked to from extensionss.shtml with a
  # short description.
  # make sure the Models Library and Community Models pages
  # is still OK -- change symoblic links
  # ln -s ../4.1/models models/models
  # ln -s ../4.1/NetLogoLite.jar models/NetLogoLite.jar
  # ln -s ../../4.1/NetLogoLite.jar models/community/NetLogoLite.jar 
  # hand update models/index.cgi with "Added on ..."
  # files that probably have an old version number
  # faq.html, behaviorspace.html , hubnet.html,
  # models/model.cgi and models/community/model.cgi
  # in models/community/model.cgi make sure to add or
  # update the case that sets the most up to
  # to date version of each release (i.e. 3.0 -> 3.0.2). 
  # There's probably a  better way to do this, if so, do it!
```

## Announcing

**DID YOU TAG THE RELEASE YET?**

Check that the milestone is marked as closed on GitHub, by reassigning any remaining open tickets to a future milestone.

Update the NetLogo pages, including the download forms; be sure to actually grep for the old version number, because if you don't, you're almost certain to miss some.  Also the what's new notice on the Models Library page.

Send the release bullets to `ccl@ccl.northwestern.edu`.

Update the public release announcement in `dist/announce.txt`, and send it to Uri for him to send out.

**DID YOU TAG THE RELEASE YET?**

## After releasing

Ask ccl-tech to roll over the download log?

Bump the version number again in version.txt and change the build date back to `INTERIM DEVEL BUILD`.

Maybe run benchmarks.

Maybe update architecture page, devel requirements page, and others in wiki.

If public, announce on the netlogo account on Twitter.

If Uri made changes to the release announcement when he sent it, see if any corresponding changes need be made at [[Release notes]].

**DID YOU TAG THE RELEASE YET?**
