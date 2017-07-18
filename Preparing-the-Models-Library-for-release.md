Here are the steps that should be followed to prepare the Models Library for a new NetLogo release.

## Setting up your local git repository

We are going to start from scratch, only assuming that you have a Unix terminal and **git** working (and a basic knowledge of how to use both).

First, let's get a copy of NetLogo from GitHub. Move to the directory under which you want to clone NetLogo and run:

```text
$ git clone -b 5.x https://github.com/NetLogo/NetLogo.git nl
$ cd nl
```

This will put the NetLogo code in the `nl` directory. In the steps that follow, you will have to run some commands from the `nl` directory and other commands from the `models` directory under it. To make clear which location you have to run them from, we will try to prefix commands with either a `nl$` or a `nl/models$` prompt.

Don't forget the `-b 5.x` part of the `git clone` command. This will tell git to get the `5.x` branch

At this point, your `models` directory will be created, but empty. To download the content from the models repo, do:

```text
nl$ git submodule update --init
```

This will initialize and update all the NetLogo submodules, including the models library but also the bundled extensions and the Mathematica-Link.

At this point, you should try to build NetLogo:

```text
nl$ ./sbt all
```

Hopefully, all will go well. If it doesn't, the [[Building]] page is your best bet for help.

Now since we are going to presumably update some models, we need to make sure that you are able to push to remote models repo. If you do:

```text
nl$ cd models
nl/models$ git remote show origin
```

You should see the following lines in the output:

```text
  Fetch URL: https://github.com/NetLogo/models.git
  Push  URL: https://github.com/NetLogo/models.git
```

Note that all of this is useless if you don't have an GitHub account with write access to this repo. Someone from the devel team should be able to help you if that is not the case.

Now one last thing before we can start updating models:

```text
nl/models$ git branch
```

...should tell you:

```text
* (no branch)
  5.x
```

We're not on a branch! The reason for this is related to the way git submodules work. A submodule doesn't point to a branch: it points to a particular commit. So your git head is currently at whichever commit the NetLogo `5.x` branch points the `models` submodule to. This is fine if you plan to leave the model library alone, but that is not our case. We need to be on the models' `5.x` branch:

```text
nl/models$ git checkout 5.x
```

Again, make sure you are in the `models` folder. You do **not** want to check out the `5.x` branch of the main NetLogo repo. (Note that both the all branches of NetLogo currently use the `master` branch of the models library.)

You should also generally be careful that the branch checked out in models submodule is not changed without you realizing it. Running `nightly.sh` on the main repo, for example, runs `git submodule update --init`, which checks out whichever commit the submodule points to. So if you run `nightly.sh` at any point, `master` won't be checkout anymore in `models` (and you'll need to check it out again). Running the `extensions` task in `sbt` (or anything that depends on it, including `all`) also has the side effect of running `git submodule update --init`.

If you have made it this far without being too confused, we are actually ready to start _doing_ stuff!

## Adding or updating models in the library

This is the step where you actually update the models library. You may add brand new models, overwrite existing ones with new versions or just move some files around.

To verify the content of a change before committing it, it is often useful to run:

```text
nl/models$ git diff
```

You should do a separate git commit for every change that you make, and every commit should be linked to [a GitHub issue in the models repo](https://github.com/NetLogo/models/issues). To link a commit to an issue, just include the issue number (e.g., `#42`) in the commit message. These issues don't have to be too detailed, but they should be associated with a NetLogo release milestone, as they are what the dev team will use to build the release notes for a new NetLogo version.

## Push to GitHub

The next check is to push your changes to GitHub and to let automated tests tell you if there is anything wrong with them.

We used to have a bunch of scripts that needed to be run manually, but this is now taken care of by the Travis continuous integration server. To see the results of the most recent tests on the models repo, go to:

https://travis-ci.org/NetLogo/models

Travis will also send you an email if you push changes that fail the tests.

Error messages from the tests should be fairly explicit, but if anything is unclear, your best bet is probably to look at the test code:

https://github.com/NetLogo/models/tree/master/src/test/scala/org/nlogo/models

Feel free to add comments to the code to clarify things if needed.

### The case of URLs

[One of our tests](https://github.com/NetLogo/models/blob/master/src/test/scala/org/nlogo/models/InfoTabUrlTests.scala) checks that URLs in the info tab are valid. While this is a _very_ useful test to have, it sometimes fails because a web page is only temporary unavailable or a server takes too long to respond. If you suspect that this is the case, try [restarting the build](https://i.stack.imgur.com/e4M0e.png) later to see if it still fails before changing the URL.

## Make sure each model has a suitable preview image

Some models have automatically generated previews, others are manually generated. The automatically generated ones are listed in .gitignore; the manual ones are checked into version control. We have an automated test to make sure that this is the case.

To generate a preview image for a model, you will need to use **sbt**. In addition to building NetLogo, **sbt** is used to run various tasks related to that process. Generating preview images is one of those tasks.

To run **sbt**, go the main repo's root directory and do:

```text
nl$ ./sbt
```

This will take you to the **sbt** command prompt. You can get out of **sbt** at any time by typing `exit`.

If you now type `tasks`, you will get a list of all the tasks that **sbt** supports. Those tasks are defined in a bunch of `.scala` files in the `project/` directory, should you ever want to look at them. The two tasks we are interested in at the moment are `all-previews` and `preview`. As you might guess, `all-previews` generates preview images for all models in the library, while `preview` takes the name of a model as an argument and generates the preview image for that specific model.

Running `all-previews` will take a while, but might be worth it if you have a bunch of new models. When you are in the refining stage (i.e., tweaking a preview for a specific model), `preview` is your friend:

```text
> preview "models/Sample Models/Biology/Wolf Sheep Predation.nlogo"
```

If you find a model (among those you modified or added) that does not have a suitable preview image, there are two ways to go about it:

- Tweak the model's preview commands to get a usable image. You can do that in the Preview Commands Editor (as of `hexy`) or directly in the model file: see [[Unofficial features]]. Don't forget to commit your changes.

- Make an image yourself, add it to the repo, and in the model's preview commands (again, directly in the model file) put `need-to-manually-make-preview-for-this-model`. This should used only as a last resort because:
  - Preview commands are useful for testing;
  - Manual previews add bulk to the repo and risk getting out of sync with the model.

A final step: if there are new models that will have automatically generated previews (whether you have tweaked the preview commands or not), you need to add the `.png` files to `models/.gitignore`, so that they _don't_ get saved in the repo. If you go to the `models` directory and do `git status`, you'll see those that git would be adding: just copy the paths of those that should not be there to `.gitignore`. If you re-run `git status` after that, they should not appear anymore.

## Resave models in the library with the latest NetLogo version

This step requires that the NetLogo version you just cloned be identified as the version we are about to release, not as the previous one. You can check that by running NetLogo (nl$ ./sbt run) and looking at the **About** item in the **Help** menu or by running:

```text
nl$ head -1 resources/system/version.txt
```

If the version number is not updated yet, ask someone from the dev team.

The original motivation for this step was that the version number saved in the model file appears on the [Modeling Commons](http://modelingcommons.org) website and it looked weird to have most model from the NetLogo Model Library appear to have been saved with various older earlier versions of NetLogo.

This step is handled by a `ModelResaver` object in the `org.nlogo.tools` package. To run it, fire up sbt:

```text
nl$ ./sbt
```

This will take you to the sbt command prompt, indicated by a `>`. Now run the `ModelResaver`:

```text
> netlogo/test:runMain org.nlogo.tools.ModelResaver
```

It opens and saves all models in the library, excluding 3D models. To resave the 3D models, you will need to run it again separately, starting sbt with `./sbt -Dorg.nlogo.is3d=true`.

It's possible that you see some error message during the process (e.g., "MIDI is not available") but those should not interfere with the process. If some models truly fail, you should get a list of `FAILED MODELS:` at the end.

Assuming the model repo was clean when you started (it should be), you can check what the script actually did to your model files by going back to the `models` repo and running:

```text
nl/models$ git diff
```

If all looks well, just commit everything:

```text
nl/models$ git add -A
nl/models$ git commit -m "update model version numbers"
```

Resaving all the models like that with require regenerating all the model checksums, which is the next step in the process anyway.

## Update the models checksums

You can also find a bit of info about checksums in the **Model checksums** section of [[Unofficial features]]. Actually, you should read that before you go on. Checksums are built by running a models' preview commands and taking the SHA hashes of the resulting world (via `export-world`) and view image. All models that were changed need to have their checksums updated, and since we updated version numbers in models in the previous step, that's all of them.

From the main repo, do:

```text
nl$ ./sbt all-checksums
```
Note, however that `all-checksums` does **not** automatically delete checksums for models that are no longer present in the library, so if you have moved a model, the old checksums will linger on, which will cause problems when running tests. You could delete old checksums by hand, but the quick and dirty way is to wipe out `checksums.txt` (you can `echo "" > test/checksums.txt`) and let `all-checksums` regenerate the whole thing.

**sbt** takes care of updating `test/checksums.txt`. The only thing left for you to do is to make sure `./sbt test-checksums` still passes.

### A note about previews and checksums for 3D models

These have to be done separately (there is, in fact, a `checksums3d.txt` file). The process is the same, but you have to start sbt with:
```text
nl$ ./sbt -Dorg.nlogo.is3d=true
```

Note that the graphics checksums stored in `checksums3d.txt` are actually 2D checksums, because NetLogo cannot, [at the moment](https://github.com/NetLogo/NetLogo/pull/833), headlessly generate 3D previews. While this may seem a bit strange, it is still potentially useful for catching regressions.

## Updating the main repo

There are three things that need to be done in the main repo:

### Updating the `models` submodule

As we mentionned earlier, the `models` repo acts as a git submodule in the main `5.x` repo. This means that the main repo points to a particular commit in the `models` repo. We need to update it up to point to the latest commit.

**git** should already be aware that some changes have been made in the submodule. If you go to the main repo and do `git status` you should see:

`#	modified:   models (new commits)`

To commit these changes, simply do:
```text
nl$ git add models
nl$ git commit -m "update models submodule"
```

You can see which `models` commit the main repo now points to by doing:
```text
nl$ git ls-tree HEAD models
```

This should be the same commit as the current HEAD of the `models` repo, which you can look at by doing:
```text
nl$ cd models
nl/models$ git log -1
```

### Updating the multiply categorized models in `bin/release.sh`

If any models need to be multiply categorized (e.g. in both **Sample Models** and **Curricular Models**, or in both **Biology** and **Social Science**), make the needed changes to `bin/release.sh`.

Any change to `release.sh` should be reviewed by the developer responsible for building the release.

NOTE: Once [PR#1465](https://github.com/NetLogo/NetLogo/pull/1465) has been merged, cross-referencing models is done by updating changes in crossReference.conf within the models library repository. The developer responsible for building the release may be asked to review this file. See [the models library wiki](https://github.com/NetLogo/models/wiki/Models-Cross-Referencing) for more information on updating this file.

### Updating the credits

If any new names should be added to the credits in `resources/system/about.txt`, add them.

## Paying special attention to models used for tests

In the `test` directory of the `models` repo, you will find a few files with the `.txt` extension. These files define some [NetLogo language tests](https://github.com/NetLogo/NetLogo/wiki/Language-tests) using models from the library. If any of the models used in these tests are modified, you should make sure that the tests still pass. You can do that by running:

```text
nl$ ./sbt "test-only *TestModels"
```

Note that these tests can be brittle. The tests using `Artificial Neural Net - Multilayer.nlogo`, for example, rely on the behavior produced using a specific random seed. If the model is changed ever so slightly, a test might fail. In case of a failure, you will need to figure out if it's a "real" failure (i.e., due to a bug that was introduced somewhere) or if it's just a matter of, say, finding a new random seed that works for this specific test.

## Doing a final check

At this point you should make sure that you don't have any un-committed changes in either the main or the `models` repo. This would also be a good time to push your changes to GitHub if you have not already done so.

When you think everything is done for release, run `bin/release.sh` (fom the main repo) yourself and make sure that it doesn't fail because of models issues. (This is the same script someone on the devel team will run; you might as well catch any problems ahead of time.)

(Note: **Don't** commit models once you've run `release.sh`. If the script made any changes to models, use `git reset --hard` to undo them.)

The script is made to be run on MacOS. It will perform at least _some_ steps correctly on Linux, but you should **not** rely on that.

The script is going to start by asking you a bunch of questions:

```
Do you want to build Windows installers?
Require model preview images be present?
Rsync to CCL server when done?
```

Since you are just testing, you can answer <kbd>N</kbd> to all of those.

It is also possible that you get warned that:

```text
Mathematica-Link/JLink.jar missing. copy it from a Mathematica installation (or the 4.1 branch, if you're a CCL'er)
(it's needed to compile the link, but we don't have a license to distribute it)
```

Further instructions for CCLers are [here](https://capture.sesp.northwestern.edu/wiki/pages/c3u4B1d7/NetLogo_in_Subversion.html) (but you can also just ask someone from the dev team).

## Tagging the model library for release

Once a release has been produced by the dev team, the models repository should be tagged with the version number of the release so that it's easy to see which commit was used in the release. You can see the already existing tags by running:

```text
nl/models$ git tag
```

To add a new tag, use the following command, replacing, of course, `5.0.6` by the right version number:

```text
nl/models$ git tag -a v5.0.6
```

This tags your local repo, but the new tag won't be pushed to GitHub until you do:

```text
nl/models$ git push --tags
```

## Final step

Have you learned anything new during the process? Was there any misleading information or mistakes on this page? **PLEASE UPDATE THIS PAGE!**
