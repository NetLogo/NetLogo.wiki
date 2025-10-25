## Version number

### Summary of places to update

* Generate new copies of the light mode and dark mode banners (details below)
* `netlogo-gui/resources/version.txt` (the date, too)
* `parser-jvm/src/main/resources/version.txt` (the date, too)
* `CITATION.cff` (the date, too)
* `netlogo-gui/src/main/app/HelpActions.scala`
* `netlogo-gui/src/main/window/EditDialog.scala`
* `netlogo-gui/src/main/window/QuickHelp.scala`
* `netlogo-gui/src/test/workspace/OpenModelTests.scala` (in 4 places)
* `parser-core/src/main/core/model/ModelXMLLoader.scala`
* `parser-core/src/main/core/Model.scala`
* `models/src/test/scala/org/nlogo/models/VersionTests.scala`
* `file.open.transitionGuide.url` GUI strings (for all languages)
* `build.sbt`
  * `version` (twice)
  * `isSnapshot := false` (thrice)
* `project/Build.scala`
  * `marketingVersion`
* `test/reporters/Version.txt` (only if major or minor release)
* Mathematica Link (only if major release)

### Example commit

[Here is a sample version update commit](https://github.com/NetLogo/NetLogo/commit/bbdb2479257efd37921a1e1d400f2e40c2618f06) for reference.  This is for release purposes only, and the snapshot should be [reset immediately after the build and package are complete](https://github.com/NetLogo/NetLogo/commit/7d3e2a1e128f43c122c6e6551b020a727a77cf0c).

### `version.txt`

If needed, update the version number and build date in the appropriate `version.txt` file. For any serious release, the date should be of format `<month> <day of month>, <year>` (i.e. `Octember 42, 2525`).  For internal test releases, it's good to give the version name `<version number>-RC<release candidate number>` (i.e. `5.6.3-RC27`). For non-serious builds, simply put `INTERIM DEVEL BUILD` as the date.

### Updating banners on Figma

  * To find the banners in Figma, open the "NetLogo Design 2025 (New)" document
  * Go to the "GUI Design: Prototype" page
  * Find it in the section labeled "Color Picker" at the bottom
  * Export them
  * Extract them locally
  * Place them at `netlogo-gui/resources/images/banner{,-dark}.png`

### Other

If needed, bump the version and release date in `CITATION.cff`.

For testing purposes, also update the default version number specified in the `org.nlogo.core.Model` class.

If you're updating a minor version (6.0 to 6.1), also consider these updates:

* If the major or minor version number has changed, update the transition guide URL (stored under key  `file.open.transitionGuide.url` in GUI_Strings). Note this doesn't need to track the complete specific version number either.
* Consider updating the version compatibility tests in `org.nlogo.api.VersionTests`.  Here is [an example commit](https://github.com/NetLogo/NetLogo/commit/46b87594ecef16ea18f4ac9de42eb46db53c7b92) with minor version test changes.  Potentially these tests could be completely automated to handle these minor (and major) version updates.

## Other things to update

### Summary

* Team members and copyright year in `shared/resources/system/about.txt`
* In SBT, run `resaveModels;netlogo/allChecksums;headless/allChecksums;threed;netlogo/allChecksums;twod`
  * This will resave all models with the new version number, and update all of the checksums to be based off of that version number

### Non-summarized

Once you have the version number chosen, run `resaveModels` in SBT to re-save all of the models with the new version number.  Then, run `netlogo/allChecksums`, `headless/allChecksums`, and `threed;netlogo/allChecksums` to generate new checksums, since the models were all changed by `resaveModels`.

If needed, update the copyright year in `shared/resources/system/about.txt`. If the year changed, it's also an opportune time to make sure all source files have the GitHub link at the top. (This should be automated, but presently isn't.)

## Deprecations (major version releases only)

Check all deprecated API functions and remove them entirely.  Make sure to document these removals in the appropriate wiki locations, like the [[Controlling API]] and the [[Extensions API]].

## Updating libraries and Java versions

Check for newer versions of Java, Scala, JOGL (which has special steps: [[JOGL]]), asm, `PicoContainer`, and others—just kidding, though, because the time to make that change is **not** *right before a big release*.

But if you're first looking to do this as you're making the release, @TheBizzle would say that you're just kind of clowning. 🤡  Changing out libraries introduces new risks, and creates additional work for you (in terms of testing, potential bugfixing, and updating licensing documentation), when you're already doing something fairly burdensome (i.e. making a release).  If you want to update a library now, you are advised to instead make note of it and do it earlier in the next release cycle.

The same logic applies to updating Java versions, which can introduce bugs, and the application needs to be UI-tested on all platforms to verify that things are still good (as this has created very real problems in the past).  In light of this, updating to a bugfix release of the JDK at this point might be passable, but you should do major Java version changes far earlier in the release cycle.

Anyway, while you're at it, update `docs/requirements.md`, if system requirements have changed.

## Extensions

`bundled-libraries.conf` needs to be updated to list *all* bundled libraries and their latest version numbers.

If you are publishing a version of NetLogo with a new minor **API** version (e.g. moving from 6.1 to 6.2), ensure that the respective (e.g. 6.2) branch exists in the NetLogo/NetLogo-Libraries repository.  If it doesn't, the Extension Manager will break.  You must also update the `libraries.conf` file in that repository so that all of the `downloadURL` values point to files on the new branch.  Note that this is [the **API** version](https://github.com/NetLogo/NetLogo/blob/hexy/netlogo-core/src/main/api/APIVersion.scala), not [the NetLogo application version](https://github.com/NetLogo/NetLogo/blob/hexy/netlogo-core/src/main/api/Version.scala).

Note that the location of the `libraries.conf` file is controlled by [a config file on the CCL server](https://ccl.northwestern.edu/netlogo/config/libraries-location.conf) that can be updated without a full re-release of the NetLogo desktop package.

## Updating the NetLogo Web export page

NetLogo desktop includes [a standalone version of the NetLogo Web simulation page](https://github.com/NetLogo/NetLogo/blob/hexy/netlogo-gui/resources/system/net-logo-web.html).  This needs to be periodically re-updated to include the latest work on NetLogo Web.  To update:

* Browse to http://www.netlogoweb.org/web, then click the HTML export button to get a static copy of the page
* Rename and replace the existing `net-logo-web.html` file in the NetLogo repository
* Open the file, find the `<script>` element with `id="nlogo-code"`
* Delete and replace the empty model code that was inserted into the the element with a couple of special tags, like so:  `<script type="text/nlogo" id="nlogo-code" data-filename="<NetLogoModelName />"><NetLogoModel /></script>`
* Use this modified file as a replacement for `netlogo-gui/resources/system/net-logo-web.html`
* Test it out with `File > Save As NetLogo Web...` from the GUI
* This step creates a lot of differences with the previous version, so give it its own commit

## App icons

The app and model file icons are stored in `dist/configuration`, and are used during the final packaging step to create the required app icons for each platform. These should include the following images:

* `NetLogo.png`
* `NetLogo3D.png`
* `HubNetClient.png`
* `Behaviorsearch.png`
* `Model.png`
* `ModelOld.png`
* `BehaviorsearchModel.png`

All provided images must be square, and should ideally be 1024x1024px to ensure maximum fidelity on the largest screens.

## Pre-release checklist

### Legal issues?

Think: Are there any legal issues around the release?  For example, did we add any new third-party software?  Did we update any third-party software whose legal info might have changed?

If any legal info needs to get updated, it goes in 3 places:

* `README.md`
* `about.txt`
* `copyright.html.mustache`

### Checks on code

* Check that any classes that have serial version IDs have had those IDs changed if the classes have changed in ways that break serialization (note that you must check all superclasses as well). `grep serialVersionUID **/src/**/*.java` to find any values that are not 0L or 1L<br> `grep  serialVersionUID **/src/**/*.java | grep -v " = [01]L"`
* Run `bin/findbadsource.scala` to find various problems with Scala and Java source files
* If any of the above checks failed & you fixed it, return to the top of the list and run them all again to make sure your fixes didn't cause new problems

### Checks on docs

* `bin/spellcheckdocs.scala` (make false positives go away by adding to `dist/docwords.txt`)
* Are docs are in-sync with the software?
* See if the list of sections in the Models Library has changed

### Benchmarks

Use the `benchmark` and `benchmarkGUI` tasks in SBT to check for performance regressions.
