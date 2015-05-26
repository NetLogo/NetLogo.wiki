Here are the steps that should be followed to prepare the Models Library for a new NetLogo release.

(Lots of changes are currently ongoing following https://github.com/NetLogo/models/pull/54. While this will make the whole process easier, it also means that the current page needs to be updated: https://github.com/NetLogo/models/issues/59.)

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

Again, make sure you are in the `models` folder. You do **not** want to check out the `5.x` branch of the main NetLogo repo. (Note that both the `5.x` branch of NetLogo use the `5.x` branch of the models library.)

You should also generally be careful that the branch checked out in models submodule is not changed without you realizing it. Running `nightly.sh` on the main repo, for example, runs `git submodule update --init`, which checks out whichever commit the submodule points to. So if you run `nightly.sh` at any point, `5.x` won't be checkout anymore in `models` (and you'll need to check it out again). Running the `extensions` task in `sbt` (or anything that depends on it, including `all`) also has the side effect of running `git submodule update --init`.

If you have made it this far without being too confused, we are actually ready to start _doing_ stuff!

## Adding or updating models in the library

This is the step where you actually update the models library. You may add brand new models, overwrite existing ones with new versions or just move some files around.

To verify the content of a change before committing it, it is often useful to run:

```text
nl/models$ git diff
```

Pay special attention to the occasional presence of the "Copyright" notice at the end of the code tab section and the "HOW TO CITE" and "COPYRIGHT AND LICENSE" sections at the end of the info tab section. These should **not** appear in models committed to the library. They are added by the `notarize` script that is run during the release process and this script will fail if these sections are already present in a model. When they end up in a modified model, it is often because the person that made the changes took the model from a released version of the library instead of downloading the model from https://github.com/NetLogo/models like they should have. In any case, these sections should be removed before committing a model to the library.

You should do a separate git commit for every change that you make, and every commit should be linked to [a GitHub issue in the models repo](https://github.com/NetLogo/models/issues). To link a commit to an issue, just include the issue number (e.g., `#42`) in the commit message. These issues don't have to be too detailed, but they should be associated with a NetLogo release milestone, as they are what the dev team will use to build the release notes for a new NetLogo version.

You don't have to push everything to GitHub just yet. You can do that just before updating the submodule pointer in the main repo.

## Run the various checking scripts in the `models/bin` directory

Those scripts are meant to find potential problems with models.

To run these scripts, you must be in the main repo and type:

```text
nl$ ./models/bin/script_name.scala
```

In good Unix fashion, these scripts will terminate without outputing anything if no problems are found.

Note that, as of [this commit](https://www.assembla.com/code/models/git/commit/38240cbe3f945b703aa4cbd22f3e28c320b58c19), Scala scripts use `/usr/bin/env` to run your default Scala installation. If you're on Ubuntu (13.04, as of 2013-08-06) this is Scala 2.9.2, and for some reason, scripts using `/usr/bin/env` just hangs or complain about no bangshe (`!#`) if you try to explicitly run `scala /path/to/script.scala`. The one way I found around this is to explicitly run Scala 2.10, e.g.:

```text
~/bin/scala-2.10.2/bin/scala models/bin/script-name.scala
```

Here is the list of the scripts and what they check for:

(Feel free to add more detail as to what each script does and, more importantly, what should be done if problems are found.)

### `./models/bin/findbadpatchsizes.scala`

Checks if any models have non-integer patch sizes.

### `./models/bin/findbadwhatisit.scala`

Checks if any models have too-long first paragraphs of info tabs.

### `./models/bin/findtabsinmodels.scala`

Checks if any models have tabs characters in them.

### `./models/bin/findbadinterfaces.scala`

Checks if any models have malformed interface tab sections.

### `./models/bin/findbadgraphicswindows.scala`

Checks for wrongly sized graphics windows.

It finds models with the following problems:

- Patch size is not an integer.  (This is allowed, but usually it wasn't actually intended by the model author, and models tend to look nicer if the patch size is an integer.)

- View is narrower than the minimum necessary for the controls to be visible in the control strip. Sometimes this is the result of an effort to de-emphasize an unused view by making it small. If this is desired, it's better to decrease world-height to 0 and leave world-width alone (or decrease it to a moderate value instead of a very small one).

- If the computed size and actual size differ by less than one pixel, it's usually the former problem.  If the computed width is much smaller than the actual width, it's usually the latter problem.

### `spellcheckmodels.scala`

Finds spelling mistakes in models. You can make false positives go away by adding words to `dist/modelwords.txt`.

Note that the script will catch some false positives that are due to the fact that a `\n` immediately precedes a well spelled word. In this case, the script will report `nword` as a mistake. It would be nice if this was fixed eventually, but so far, we've dealt with cases like this by adding `nword` to `dist/modelwords.txt`.

**If you have made any changes to the models after running the scripts, be sure to commit those.**

## Make sure each model has a suitable preview image

Some models have automatically generated previews, others are manually generated. The automatically generated ones are listed in .gitignore; the manual ones are checked into version control.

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

- Tweak the model's preview commands to get a usable image. (You do that directly in the model file: see [[Unofficial features]].) you have one you don't do anything with it since the devel team member who builds the release will generate the same image themselves on their own machine. Just don't forget to commit your changes.

- In the manual case, you can make an image yourself by any method, add it to the repo, and in the model's preview commands (again, directly in the model file) put `need-to-manually-make-preview-for-this-model` (There are many examples of this in the repo.)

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
> test:run-main org.nlogo.tools.ModelResaver
```

It opens and saves all models in the library, excluding 3D and HubNet models.
(3D and HubNet are excluded because they are not on the Modeling Commons, but if someone
wants to bother adding support for those models in this script, it would be a good thing.)

The `ModelResaver` fires up the NetLogo GUI because headless NetLogo has no saving facility.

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

## Updating `legal.txt` to reflect the new or changed models

At some point later in the process, you are going to run the `notarize` script that adds copyright notices the models. This script uses the information in `legal.txt` (located in the root `models` directory) to do it's job.

An entry needs to be added to `legal.txt` for each new model, and some modified models might need to be updated. If you have moved a model from one folder to another, you should also make sure that this is reflected here.

You should also make sure that none of the new or updated models contain a copyright notice at the end of the code tab or the info tab. It is the job of the notarize script to add those. The `.nlogo` files in the models repository should not have them.

Further instructions are included in the `legal.txt` file itself.

Don't forget to commit your changes to `legal.txt`.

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

(Note: **Don't** commit models once you've run `release.sh`, as it runs `notarize.scala`. See next section.)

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

## Notarizing models

One of the things `bin/release.sh` does is run `models/bin/notarize.scala`. You can also run `notarize.scala` on its own, for faster testing (`release.sh` is slow) or because you're on a platform where `release.sh` is not working.

This scripts adds copyright information to all models in the library (using what is in `legal.txt` as input). The reason for testing is that the script is fairly brittle. For it to work, each model *must* have a `## CREDITS AND REFERENCES` section title at the *end* of it's info tab with *no whitespace after*. If any of these conditions are not met, the script will fail. If it fails, `release.sh` fails as well and the build cannot be produced by the dev team.

The purpose of running it at this point is just testing, however: it is very important that you *don't commit* any changes to the models once that information has been added, because we **don't** want it to be there in the repo. This means, among other things, that if you have pending changes that you _do_ want to commit, you should do that _before_ notarizing the models. Assuming everything was duly committed before you ran `notarize`, the easiest way to discard the changes it made is to run `git reset --hard` on the model repository.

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
