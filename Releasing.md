## Overview

Here's how to build NetLogo release bundles.

Some of this information is usable by anyone. Some of it only applies to developers at Northwestern doing official CCL-sanctioned releases.

As you work through these instructions, look for things which could be more fully automated  and automate them!

## "Easy Mode" Linux builds

If you only care about obtaining a Linux build, you can do skip all of this other stuff and get one pretty easily by following the instructions [here](https://github.com/NetLogo/NetLogo/wiki/Releasing-%E2%80%90-Linux-(via-Docker)).

## Prerequisites

### Overview

The release build process is currently split into three steps:

1. A full build of NetLogo and various components that must each be done in the target OS
2. OS-specific packager generation which *must* be done on the target OS
3. The NetLogo page generator and uploader, which can be done on any OS

### General dependencies

* `jpackage`: included with the JDK.
* `npm`: must be in your path. Used to build the PDF version of the NetLogo manual.
* `python3` and `numpy`: Python must be in your path, and numpy must be installed with pip. Needed for the python extension test.
* `aspell` : must be in your path. Needed for documentation spellchecking. On MacOS can `brew install aspell` in a terminal window if you have `Homebrew`.
* `ImageMagick`: must be in your path (command is called `magick`). Required for banner image creation on all platforms, as well as app icon creation on Windows and Mac. [Installation information](https://imagemagick.org/script/download.php).
* `create-dmg`: required for installer creation on Mac. Can be installed with `homebrew` or from the [GitHub page](https://github.com/create-dmg/create-dmg).
* `yarn`: required for building the docs and user manual PDF. [Installation information](https://classic.yarnpkg.com/lang/en/docs/install).

### Setting up JDKs

The pre-2025/NL7 release system tried to do all sorts of "clever" sorcery, in a vain attempt to automatically find JDKs based on the operating system.  For NetLogo 7, that was discarded and replaced with build-makers just explicitly stating the JDKs that they want to use for their build, as described in their `.jdks.yaml` file in the root of the repository.

The format of a JDK entry in the file will look something like this:

```yaml
- vendor:       "OpenJDK"
  version:      "17.0.2"
  architecture: "64"
  path:         "/my/favorite/jdk-store/jdk-17.0.2/"
```

Valid values for `architecture` are `"32"` or `"64"` for Windows and Linux, and `"x86_64"` or `"aarch64"` for Mac.

The `path` should be the value that you would otherwise use for a `JAVA_HOME` value, such that the expected executables are all present relative to `path` (e.g. `bin/java`, `bin/javac`, `bin/jpackage` (and with `.exe` at the ends of the names of those executables, on Windows)).

## Pre-release tasks

For the list of things that you should update, check, and verify before making an official release, see [this page](https://github.com/NetLogo/NetLogo/wiki/Releasing-%E2%80%90-Pre%E2%80%90release-tasks).

## Release notes

As a developer, you're not responsible for writing the full release notes, but you need to make a change log that will serve as the skeleton for the release notes, and get that change log approved by The Powers That Be, and then into [the change log file](https://github.com/NetLogo/Helio/blob/main/apps/docs/autogen/versions.md).

Before embarking on this quest, check out the relevant milestone on GitHub.  Re-assign any remaining issues.

Then, there are many strategies that can be used for building the change log.  One is the `bin/issues.scala` script, but that requires that everything in GitHub be mega-well-organized.  It's not very realistic.  Another is [the private wiki](https://github.com/NetLogo/ccl-devel-internal/wiki/), where you can accumulate release notes as you go along, but that requires constantly updating that document.  What's more, everything needs to end up in Google Docs eventually, anyway, so that it's accessible to The Powers That Be, so using the internal wiki isn't advisable, either.

Here's @TheBizzle's preferred strategy: When you're about ready to build, just read through the Git log since the tag of the last release.  It won't be fun or quick, but it will be accurate.  Also, make sure to check the Git logs of the submodules (e.g. Models Library, extensions, Mathematica Link, BehaviorSearch).  You can probably get the Model Czar to supply you with a summary of the changes to the Models Library.

Also, make sure that you note any known regressions for inclusion in the release notes.  If stuff that people would ordinarily expect to work is broken, we typically remind them about it in every release.

Once you have a change log assembled, get it into a Google Doc that's shared with The Powers That Be.

After they eventually give you a finalized version of the release notes, copy the change log from that document and add it to change log file in Helio (`versions.md`).

## Building

### Overview of commands

Once your JDK has been entered into `.jdks.yaml`, you just need to run a few commands.

  * `dist/buildNetLogo` will do the actual build
  * `dist/package<platform>Aggregate <jdk>` will bundle up the relevant files for distributing to the public, and drop them into `dist/target/downloadPages`
    * `<platform>` will be `Win`, `Mac`, or `Linux` depending on which platform you're building for at the moment (likely constrained by which operating system is running on the machine that you're running this command on)
    * `<jdk>` is the name of a JDK, as computed from the information describing it in `.jdks.yaml`
      * For example, the JDK described in the example above would go by the name `OpenJDK_17.0.2_64`
      * **You can simply press `Tab` to get a list of valid options**, as pulled from `.jdks.yaml`

### Building

Once all the desired changes are in, and the release notes have been finalized, it's time to build.

How to build on...

  * [Windows](https://github.com/NetLogo/NetLogo/wiki/Releasing-%E2%80%90-Windows)
  * [macOS](https://github.com/NetLogo/NetLogo/wiki/Releasing-%E2%80%90-Mac)
  * [Linux](https://github.com/NetLogo/NetLogo/wiki/Releasing-%E2%80%90-Linux)
  * [Linux via Docker (AKA easy mode)](https://github.com/NetLogo/NetLogo/wiki/Releasing-%E2%80%90-Linux-(via-Docker))

## Testing

In order to be sure that the build is good, perform the "smoke tests" described on the [[Release Testing]] page.

## Deploying

### Tagging

Once you're confident enough in the release to deploy it, tag the commit in Git.  Even release candidates should get tagged.

To tag the release, run the following:

```bash
git tag v<version number>
git push origin --tags # root being your current branch
```

### Deploying the installers for use on netlogo.org

* Go to the Cloudflare dashboard for NetLogo
* Search for "R2 object storage" and select the respective search result
* Choose the "netlogo-download" bucket
* Create a new folder for the release
* Upload the installers into it
  * Your first inclination for this will be to upload them in your browser, but Cloudflare has a 300MB limit on individual files, and all of our installers are usually bigger than that, so you need to use the Amazon AWS CLI tool to do the uploads.  Obtain that.
  * Then, in Cloudflare, search for "R2 API" and
    * If you don't already have one, make yourself an API key with "Object Read & Write" permissions in the "netlogo-download" bucket
    * If you *do* already have one, and it's expired, click the context menu and select "Roll" to refresh it
  * The resultant page will tell you an **Access Key ID** and **Secret Access Key**
  * Use `aws configure --profile R2`, and fill in the access key and secret access key; region can be `auto` and format can be `json`
    * Be careful of casing in profile names: `R2` and `r2` are treated as two different profiles
    * If you want to verify or manually modify your profile info, it gets stored in `~/.aws/credentials`
  * Now, you should be ready to upload, so navigate into a folder containing just the six installers and run this command, filling in for `<VERSION_NUMBER>`: `aws s3 cp . s3://netlogo-download/<VERSION_NUMBER> --recursive --profile=R2 --endpoint-url https://43721b444a2353a651eaa30f6c31adf0.r2.cloudflarestorage.com`

### Uploading artifacts to Cloudsmith

Ensure that your copy of the repo is pointing to the tagged commit.  Then, in SBT, run:

```
publishVersioned headless
publishVersioned netlogo
```

and, if the parser version number increased, because of changes to the parser, also run:

```
publishVersioned parserJS
publishVersioned parserJVM
```

Note that the Cloudsmith GUI allows you to delete unwanted uploads, if necessary.

### Uploading docs

Even though docs live in [the NetLogo/docs repo](https://github.com/NetLogo/docs), we don't push them directly there.  Instead, we push to Helio, and then tell Helio to deploy to the docs repo.

So, leading up to the release, things should go like this:

* Throughout the release cycle, you should have your own branch of Helio (e.g. `7.0.5`) that you're pushing doc changes to
  * Update the `PRODUCT_VERSION` and `PRODUCT_DISPLAY_NAME` values to match, in `apps/docs/.env.example`
  * You should not be pushing to Helio's `main`, because `main` gets periodically deployed for other purposes
  * The Helio submodule in `NetLogo/NetLogo` should be tracking this branch
* When you're ready to build the release, make sure that it has all of your preferred doc changes
* Get the approved changelog into `apps/docs/autogen/versions.md`

When everything seems good, and you're ready to deploy the docs, you then...

#### For a full release (e.g. v1.1.2)

* Merge your branch into Helio's `main`
* Go [here](https://github.com/NetLogo/Helio/actions/workflows/deploy-docs.yml) and click "Run workflow" to deploy the appropriate content to docs.netlogo.org
  * Be aware that this process can take 20ish minutes, so be prepared to wait
  * Hopefully this situation changes for the better, but, either way, can you estimate how long it will take by checking the duration of recent, successful runs
  * Even after it completes, it can still take up to 5 minutes before the deployed files start getting served
  * Before complaining that it didn't update, make sure that you're hard-refreshing the page
* Verify that it deploys to docs.netlogo.org/<version_number>

#### For a secondary release (e.g. v1.1.2-beta2):

From the root of your NetLogo repository, do the following:

```sh
cd helio
git clean -fdX
yarn run init
cd apps/docs
yarn run init # This one's probably not needed
HELIO_HEADLESS=1 BUILD_LATEST=false yarn run docs:all
```

This will build the docs afresh and upload them to the **docs** repo (not **Helio**).  That will kick off a workflow to publish a new version of the **docs** site, with this as the main version of NetLogo.  It's kind of bad, and the bad parts can be worked around.

First, go [here](https://github.com/NetLogo/docs/actions) and stop any workflows that are threatening to push to the site.  Then, edit [this file](https://github.com/NetLogo/docs/blob/main/versions.json) to remove the new version that was just added to the top of the file.  Once you've committed that change, Helio will build and deploy your new docs, without putting them into the version dropdown or making them the primary version that people see on the site.

### Uploading artifacts to GitHub

Once the tag is on GitHub, the changelog is visible on docs.netlogo.org, and the artifacts are on Cloudsmith, you have everything you need to create a new release on GitHub.  You can copy-and-paste the text of the previous GitHub-based releases, with the version numbers/URLs updated.

Then, just upload the latest files into the release, and mark it as the latest.

Find the relevant milestone for this release [here](https://github.com/NetLogo/NetLogo/milestones) and close it.

### Deploying download links from Directus to netlogo.org

At this point, the main thing we need to do is update the website to point its links to the installers on Cloudflare.  To do that:

* Go to the `netlogo_versions` bin
* Click the purple `+` button to add a new version
* Name it accordingly and click "Add existing"
* Add all of the existing downloads to this version
* Delete the old version
* Go to the `download_urls` bin that's a child of `netlogo_versions`
* Update the "Download URL" for each of the 6 downloads to point to what you just uploaded to Cloudflare
* Deploy it from [this GitHub Actions workflow](https://github.com/NetLogo/foundation-website-frontend/actions/workflows/deploy.yml)

### Return to being a snapshot

If all has gone well, this branch should no longer be viewed as a release, so revert everything back to `isSnapshot := true`.

## Making it public

Once we're ready to announce it:

* Push any pending updates for the [the Extension Manager listing](https://github.com/NetLogo/NetLogo-Libraries)
* Tell The Powers That Be that we're now live, and wait for them to announce it to:
  * netlogo-users
  * The NetLogo Forum
  * An in-app announcement
    * You can find old announcements to base a new one off of, in the `announcements` bin on Directus

## Post-release cleanup

* Update [Wikipedia](https://en.wikipedia.org/wiki/NetLogo) with the latest version number and date ([actual link](https://www.wikidata.org/wiki/Q672307?uselang=en#P348))
  * Make sure to mark the latest release with the :arrow_up: (preferred rank), and remove the preferred rank from the previous release
* Update wiki pages:
  * This page
  * Architecture
  * Devel requirements
  * Others
