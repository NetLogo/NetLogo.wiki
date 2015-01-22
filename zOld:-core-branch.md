Neither this page nor the related branch has really been touched since 2013.  As a result, consider this page to be generally obsolete.

The `core` branch in Git contains a reduced version of NetLogo from which many features have been removed.

The `headless` and `minimal` branches have even more stuff removed.

## Why?

The core branch is not a lightweight _distribution_ of NetLogo; it is a lightweight _sandbox_ for NetLogo development.

The smaller codebase is easier to build, understand, and modify than the full one. It builds faster and the smaller test suite runs faster.

We hope it will be useful to NetLogo developers:

 * ...as a place for new developers to learn
 * ...as a more pleasant place for anyone to begin work on proposed new features
 * ...as smaller and easier to port to new systems and environments

## Alternatives

Note that on `modelruns` (but not on `5.x`) there is a headless subproject in the sbt build. If you just want to work while ignoring GUI stuff, not even worrying about whether the GUI code even still compiles, just work in that subproject. (Type `project headless` after sbt starts, or just prefix particular commands with `headless/`, so for example `headless/test`.)

## Features present and missing

Kept features include:
 
 * very nearly the whole language
 * editable Interface tab, editable Code tab
 * Command Center
 * syntax highlighting editor
 * headless mode
 * headless BehaviorSpace
 * extensions API and a few extensions

Kept for now, but perhaps not indefinitely:

 * model runs (Review tab)
 * bytecode generator
 * ask-concurrent
 * continuous view updates

Already removed:

 * applet
 * most extensions
 * 3D view
 * NetLogo 3D
 * HubNet
 * System Dynamics Modeler
 * logging
 * compatibility with model files saved from old NetLogo versions
 * Info tab
 * models library dialog
 * BehaviorSpace GUI
 * include files GUI
 * movie making
 * printing
 * turtle and link shape editors
 * agent monitors
 * User Manual and quick help
 * world resizer controls
 * Zoom menu
 * Mathematica link
 * release bundles and installers
 * upload to Modeling Commons

## How to build it

Acquiring the branch is as simple as doing whatever you would normally do to acquire a branch through Git (either `git checkout -b <branch name> <remote> [<desired folder name>]` if you want JUST the core branch by itself, or, if you want to clone it as a branch of a NetLogo repository that already exists on your machine, `git checkout -t <remote>/<branch name>` ).

To build the code and run it, see [[Building]].  The "Quickstart" instructions apply equally to the core branch, and a lot of the detailed instructions apply, too.

## Binary distribution?

We haven't made any binary distributions, and the branch contains no provision for making any. The normal expectation is that this is for developers who will build it themselves from source.

However, you can always resort to the hacky — and much, much faster! — way of bringing code into an existing NetLogo installation by running `sbt package` to create a fresh copy of `NetLogo.jar`, and then using that to overwrite the `NetLogo.jar` located in that existing installation of NetLogo on your computer.  Then, you can run that NetLogo installation as you normally would (though, again, be aware that your NetLogo application will have a very stripped-down feature set).  Hooray!  You now have a "core NetLogo" installation!

## Headless branch

Branches off `core`, removes the entire GUI.

Currently Tortoise and Teletortoise use this branch (or branches off it, e.g. `tortoise`).

Here's a PDF of the architecture diagram (the "graffle") on this branch as of April 24, 2013: http://f.cl.ly/items/3j300b2B3X2J130p083A/depend-20130426.pdf

## Minimal branch

Branches off `headless`, removes these further nonessential features:

 * bundled extensions
 * bytecode generator
 * model checksums
 * benchmark dumps

Jenkins can build and test the minimal branch in ~5 minutes, compared to ~30 minutes for headless.
