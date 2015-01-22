Neither this page nor Models Runs has really been worked on since about 2013, so consider this page outdated and obsolete.  It is, at best, a historical record of a time long past.

* ✓ We now have a draft for a user manual: [[NetLogo's Review Tab: User Manual]]
* ✓ Fixed `Diffusion on a Directed Network.nlogo` not passing the mirroring test. The link arrows are were rendered correctly, but some links still showed up with a slightly different color. Ordering of links in fake link breeds was to blame ([commit](https://github.com/NetLogo/NetLogo/commit/f6a6b802fafad9b1f9c3b8d7d7045f38c92d8eed)).
* ✓ Perspectives: record the effect of `watch`, `follow` and `ride` and use it in replay
* ✓ Switching to a different run for the same model should nonetheless stop recording.
* ✓ Regression: using the review tab somehow makes the model dirty
* ✓ refresh run list after rename
* ✓ bring back numbers in parenthesis for duplicate run names
* ✓ Output box mirroring.
* ✓ Z-Order of widgets.
* ✓ Make interface panel scrollable in the review tab
* ✓ Live update of switches, choosers and sliders.
* ✓ Deal with zooming issues
* ✓ Interaction with BehaviorSpace: until (if ever) model runs play well with BehaviorSpace, using the latter should turn off recording.
* ✓ Fixed: When offering to save changes before switching to a different model, either respect 'Cancel' or don't offer it. Before, it told you that you are going to loose your changes and offers Yes, No, Cancel. Cancel did the same as No. Obviously not a good thing.
* ✓ Plotting
  * ✓ Plotting itself works in the `modelruns` branch.
  * ✓ Plotting actions are loaded/saved from/to file.
  * ✓ Rescaling of the x/y-axis works.
* ✓ Annotations: attached numbered bookmarks with text to ticks of interests
  * allow external code to retrieve the annotations related to a given time-range given in ticks
  * allow external code to add an annotation at a specified time
* ✓ Recording of plotting actions is turned on even when not using the review tab.
    * See [Seth's comment on a previous commit](https://github.com/NetLogo/NetLogo/commit/978cc6490447f306e6702eec3ecb6dd7cbd0ca61#commitcomment-2977932).
    * Now [fixed](https://github.com/NetLogo/NetLogo/commit/e248a5464972e905aa4697a75aed5085399c04cf).
* ✓ Minor bug fix: Record one run. Load new model. Don't start recording. No way to go back to model of previously recorded run. [(commit)](https://github.com/NetLogo/NetLogo/commit/71c57ecebfc99cd82db435f370c513dc762d575c)
* ✓ Trigger recording on calls to `display` [(commit)](https://github.com/NetLogo/NetLogo/commit/e90fe00361cde4fa78df0a8f579dd9cc05ad84f9)
    * [Seth's take on netlogo-devel](https://groups.google.com/forum/?fromgroups=#!topic/netlogo-devel/R9TmsRnTL_s)
    * Continuous updates per se are still not supported, but they are not really appropriate for model runs anyway so they probably never will be.
* ✓ Web integration for ModelSim (Jason)
    * Add `export-run` and `import-run` primitive to the [web extension](https://github.com/NetLogo/Web-Extension/commit/5d16232beae3945f625218c1b1c79274d06a812c).
    * Make sure modelruns work in WebStart.
        * That required [merging runs into `signed-5.1`](https://github.com/NetLogo/NetLogo/commit/696b6a09b108c5d979bee86b7d4ddb9e5f1eef9a).
    * Allow importing of a run at startup through WebStart.
        * The combination of the `import-run` primitive in the web extension and the `get` primitive in the [Props extension](https://github.com/NetLogo/Props-Extension) gives us that for free.
* ✓ Fixed - GUI bug:
 * if you close a run, the review UI remains populated with the last state of the run.  then, if you try closing again, you get an error ([screenshot](http://snag.gy/sR6vZ.jpg)).
 * at that point if you load a run and turn recording on, you don't actually get a recording.  In general, if you don't hit Setup, you don't get a new model run object, and so you can lose your data.  (that is, a new run object is not created until both "recording" is selected AND Setup is run.)
 * HOWEVER, I found that if you hit "close all" when the "stale" image of the closed run is on screen, you still get an error but the review tab successfully goes back to gray (no run loaded) state.  at THAT point if you check "recording" and then hit Go, you get a new run object that starts at the model's current tick state, as desired.
* ✓ Fixed - A model loaded from a run is untitled:
  * Load a run, switch to Interface tab, click [Setup], come back to Review: new run is untitled. This is because the current NetLogo model has been loaded from a run and there is no `.nlogo` file associated with it. There is probably a simple way around this.
  * Other use case: load model A, record a run, load model B, record a run, switch back to A in the run tab, record a new run: new run is "Untitled".
* ✓ Fixed excessive repaints:
      * The new code may be triggering excessive repainting of plots, impairing performance, since `repaintIfNeeded()` no longer has a `dirty()` flag it can check.  You'll need to find some sort of solution for this (at least before this went into general releases, not sure if ModelSim cares).  Originally we had calls to `Plot.makeDirty()` scattered around the code, which was error-prone (see e.g. ticket #1004 in the old tickets database).  Now that we have these events, perhaps any plotting event at all should mark the plot as dirty (needing repaint)? That might be correct and would be a lot simpler than the old scheme.
* ✓ The Histogram action should probably go away since we aren't going to want histogramming logic on the client.  Instead, the `histogram` command should result in a whole flurry of individual actions (reset the pen, plot each bar).
* ✓ Drawing layer (efficiently)
  * ✓ requires event sourcing the drawing actions like we did for plot actions
  * ✓ HubNet drawing layer not broken
* ✓ Frame caching.
    * See this commit: https://github.com/NetLogo/NetLogo/commit/e2050d7ba38c3fd12214524fe74e15c39e0a353f
    * And explanations here: https://groups.google.com/forum/?fromgroups=#!topic/netlogo-devel/vryBBUitGPc
    * Remaining possible improvement:
        * The computing of frames from diffs is a great candidate for moving to a background thread.  (By itself that doesn't help conserve space, but it might help preserve UI responsiveness even with less caching.)
* ✓ Expose currently loaded runs and save/load methods through an API.
* ✓ Migration to Scala 2.10
* ✓ Suggestion from Seth: Maybe the scrubber thingy should be disabled unless there are at least two frames, instead of enabling it as soon as there is one?
* ✓ don't break when perspectives are used
* ✓ monitors
* ✓ warn the user before they run out of memory
* ✓ text field for free entry of notes/annotations
* ✓ hide tab and turn off recording until it's requested from Tools menu
* ✓ multiple model runs from *current* model remain in memory and accessible
* ✓ naming of runs (they can be renamed when saved and there is a rename button)
* ✓ improve performance of (reverse) scrubbing / add big-step-forward, big-step-back buttons
* ✓ multiple model runs from *previous* models opened remain in memory and accessible
* ✓ model run records to memory
* ✓ GUI: scrubber with view and tick counter
* ✓ GUI: static export-interface snapshot from tick 0 (so settings are visible)
* ✓ model runs in memory are serialized to save RAM
* ✓ recording optional (in case it causes problems)
* ✓ save to disk
* ✓ HubNet-compatible (can record HubNet activities)
* ✓ load saved runs into GUI
* ✓ model file included in saved run
* ✓ sliders etc (state on setup only)
* ✓ tick counter support (don't assume frames = ticks)
* ✓ view:
 * ✓ breeds
 * ✓ drawing layer (inefficiently)
 * ✓ links (BEAGLE)
 * ✓ labels
