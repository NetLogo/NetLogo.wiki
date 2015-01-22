## Status

This page was an early planning document for a grant that has come and gone.  It is now obsolete and unlikely to be of use to anyone but a NetLogo historian.

## Summary

The abmplus branch in Git contains features and refactorings that we anticipate will become part of NetLogo modelruns. Mostly these are features associated with our ABMPLUS grant.

Among the features are:

 * Model runs, and how they work with Hubnet view mirroring
 * Teacher client (for controlling headless server-side HubNet activities) — see [[HubNet teacher client]]
 * New widget IO system (this is a devel only refactoring, not user facing, and so not really a feature)

## Model runs

The most important feature in the branch is Model Runs, because they are awesome. Model runs allow you to record, playback, and annotate a Run object, as well as saving and importing existing model runs. 

### Getting started

To get started using Model Runs, simply pull down the abmplus branch, type make, and then ./bin/sbt go. 

Model Runs work as a plugin to the abmplus branch. Plugins are currently managed by org.nlogo.app.Plugins, which is new to the abmplus branch. The Model Runs code is separate from the abmplus branch, and can be found here: https://github.com/NetLogo/ReviewTab. There is a plugins target in the Makefile on the abmplus branch, and the default target depens on it. This means that the repo will be pulled down and built whenever you run make, just like the bundled extensions. So, from the abmplus branch, if you run `make`, and then `bin/sbt go`, the branch will start with the review tab enabled.

### Design

As previously mentioned, the Review Tab is a plugin managed by `app.Plugins`. Currently, the Plugins class just creates a new tab automatically. I think it should be more general, but it is fine for now. There is a class in the ReviewTab repo in the `org.nlogo.review` package called ReviewTab, and it is the JPanel that gets added as the new tab to NetLogo.

Upon instantiation, the ReviewTab registers a TickListener with the workspace, and does all of its work on tick changes.

 * When ticks are reset, a new (empty) run is created.
 * When the tick counter is incremented, a new frame is added the the current run.

A Run is, essentially, a collection of Frames (along with some metadata and some notes), and a Frame is a container that holds the tick number, and a collection of HubNet messages representing the changes from last tick (`case class Frame(tick: Int, diffs: Iterable[Message])`). Understanding HubNet (and HubNet clients) is essential to understanding the Runs and their visualization in the ReviewTab. There are three types of messages that the ReviewTab handles: 

 * ViewUpdate
 * WidgetControl
 * Plot related messages
