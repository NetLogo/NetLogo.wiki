## Version number

### Summary of places to update

* Generate new copies of the light mode and dark mode banners (details below)
* `shared/resources/main/version.txt` (the date, too)
* `CITATION.cff` (the date, too)
* `build.sbt`
  * `version`
  * `isSnapshot := false` (thrice)
* `test/reporters/Version.txt` (only if major or minor release)
* Mathematica Link (only if major release)

### Example commit

[Here is a sample version update commit](https://github.com/NetLogo/NetLogo/commit/bbdb2479257efd37921a1e1d400f2e40c2618f06) for reference.  This is for release purposes only, and the snapshot should be [reset immediately after the build and package are complete](https://github.com/NetLogo/NetLogo/commit/7d3e2a1e128f43c122c6e6551b020a727a77cf0c).

### `version.txt`

If needed, update the version number and build date in the appropriate `version.txt` file. For any serious release, the date should be of format `<month> <day of month>, <year>` (i.e. `Octember 42, 2525`).  For internal test releases, it's good to give the version name `<version number>-RC<release candidate number>` (i.e. `5.6.3-RC27`). For non-serious builds, simply put `INTERIM DEVEL BUILD` as the date.

### Helio and the NetLogo user manual

So, leading up to the release, things should go like this:

* Throughout the release cycle, you should have your own branch of Helio (e.g. `7.0.5`) that you're pushing doc changes to
  * Update the `PRODUCT_VERSION` and `PRODUCT_DISPLAY_NAME` values to match, in `apps/docs/.env.example`
    * **Since you're preparing for a release, make sure that this has the correct version number**
  * You should not be pushing to Helio's `main`, because `main` gets periodically deployed for other purposes
  * The Helio submodule in `NetLogo/NetLogo` should be tracking this branch
* When you're ready to build the release, make sure that it has all of your preferred doc changes
* Get the approved changelog into `apps/docs/autogen/versions.md`

## Other things to update

* Team members and copyright year in `shared/resources/main/system/about.txt`

* Make sure there are no missing I18N strings for bundles that you care about
  * `dist/checkTranslations de` in SBT will check this for German
  * Whatever we have `GUI_Strings` files for, you can look at the suffixes of those files to figure out other things to input than `de`, for example:
    * `de`
    * `es`
    * `ja`
    * `pt`
    * `ru`
    * `zh`

* In SBT, run `resaveModels;threed;resaveModels;twod`
  * This will resave all models with the new version number
* Now, go into the `models` submodule, and add all of these model changes to a new commit on `main`, and then stage or commit the update to `models`, back in the root of the NetLogo repository
  * If you don't do this, your model version changes will be discarded when we go to generate the checksums
* Back in SBT, run the following: `netlogo/allChecksums;headless/allChecksums;threed;netlogo/allChecksums;twod`
  * This will update all of the checksums to be based off of the new version number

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

## NetLogo Web Export Template

This task is now performed automatically during the build, but it typically creates a lot of differences with the previous version of `net-logo-web.html` that need to be committed. Depending on the desired commit order, you can choose to do this manually before the build by running the `nlwUpdateExportFile` task in SBT.

## Banner Images

The base banner images (without version numbers) are stored in `autogen/images`. The version number is rendered onto these images during the initial build steps and the resulting images are stored in the managed resources directory. Because of this process, no action needs to be taken to update the repo with new banner images for each release, unless the base image is changed.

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
* Run `findBadSource` in SBT to find various problems with relevant source files
* If any of the above checks failed & you fixed it, return to the top of the list and run them all again to make sure your fixes didn't cause new problems

### Checks on docs

* Run `spellCheck` in SBT (make false positives go away by adding to `dist/docwords.txt`)
* Are docs are in-sync with the software?
* See if the list of sections in the Models Library has changed

### Benchmarks

Use the `benchmark` and `benchmarkGUI` tasks in SBT to check for performance regressions.
