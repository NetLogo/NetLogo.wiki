The NetLogo devel team at Northwestern is making model runs be artifacts that can be recorded, replayed, saved to disk, emailed, etc. This is for possible inclusion in NetLogo 5.1 or some other future release.

This support exists both headless and in the NetLogo GUI.

It isn't connected to BehaviorSpace (for now) and (for now) only records visible state not the complete world state.

## How to run it (snapshot)

installers built August 9, 2012 are available from:  
http://ccl.northwestern.edu/netlogo/5.1.0-M1/

## How to run it (compile from source)

Development work is happening on the [modelruns](https://github.com/NetLogo/NetLogo/commits/modelruns) branch. This branch is occasionally merged onto master, so master usually has the most recent (semi-)stable version, and modelruns has the current development version.

Here's how to build and run the branch:

```text
% git clone -b modelruns git://github.com/NetLogo/NetLogo.git nl.modelruns
% cd nl.modelruns
% git submodule update --init
% ./sbt all
% ./sbt run
```

(substitute `master` for `modelruns` throughout if desired)

The last command should launch the GUI.  It's also the only command you need to repeat in order to launch it again.

To turn on recording, enable the Review tab from the Tools menu.

Having trouble? Ask questions on [netlogo-devel](http://groups.google.com/group/netlogo-devel).

## About the code

The code is in two new packages:

 * `org.nlogo.mirror` (headless)
 * `org.nlogo.review` (GUI)

### Mirroring

The data structures underlying model runs are defined in [Mirroring.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/main/org/nlogo/mirror/Mirroring.scala). See especially the case classes at the top of the file. The representation of recordable (“mirrorable”) objects, as defined by the `Mirrorable` trait, is simple and uniform. A mirrorable is just a collection of integer-indexed variables holding `AnyRef`s (`AnyRef` is Scala-ese for `java.lang.Object`).

Note that this code makes no reference to NetLogo specifics (turtles, patches, etc) and has no dependencies (besides the Scala standard library).

### Mirrorables

The generic mirroring code is connected to actual NetLogo agents in [Mirrorables.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/main/org/nlogo/mirror/Mirrorables.scala). This is where it is specified which agent variables are actually mirrored — currently, only those variables which directly affect the appearance in the agent in the view.

### Testing

Test code that exercises both Mirroring and Mirrorables is in [TestMirroring.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/test/org/nlogo/headless/TestMirroring.scala). Reading these test cases is a good starting point for seeing how the mirroring code is actually used.

### Serialization

Model runs are serialized to bytes both for writing to disk, and for storage in memory, to save RAM. The serialization format is custom. (We considered using a standard format like Protobuf or MsgPack but it seemed like more trouble than it would be worth. Gzipped JSON is also a possibility, but compression is CPU-intensive and small updates might not compress well.)

### Rendering

To replay model runs on the screen for the user, we need to render the constructed agent state using NetLogo's Java2D-based 2D renderer. The render knows how to render instances of `api.World`. In ordinary NetLogo it's rendering an actual `agent.World` (which implements the `api.World` interface), but in model runs we give it a “fake” World that's backed by the data from a model run. See [FakeWorld.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/main/org/nlogo/mirror/FakeWorld.scala) for all the (rather gory) details.

### Model-based tests

We have leveraged the existing NetLogo regression testing infrastructure to test the model runs code as well. [TestMirroringModels.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/test/org/nlogo/headless/TestMirroringModels.scala) runs all of the several hundred models in our regression test suite (the same models used by TestChecksums), records the model runs, renders them using FakeWorld, and then checks that the resulting bitmap is pixel-for-pixel identical with the bitmap rendered from the real World.

### GUI

The model runs GUI code is in the `org.nlogo.review` package; the main file is [ReviewTab.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/src/main/org/nlogo/review/ReviewTab.scala). `ReviewTab` has the GUI layouts; much of the interesting logic is in the `ReviewTabState` class which serves as an intermediary between the GUI code and the underlying mirroring code.

### Access from APIs

There isn't (yet?) any special provision in either API making access especially convenient, but it's certainly possible and actually pretty straightforward to write code that accesses the model run in memory. Look in `App.app.tabs` to find an instance of `ReviewTab`. From there you can access the `ReviewTabState` which contains a `ModelRun`. (ask on netlogo-devel if you need further info or assistance)

## To do

### Very High

Now that plotting and indexed notes are pretty much working, I've moved a few bugs up the priority list. I will try to tackle them in parallel with documenting the review tab in the user manual, and I expect the documentation process to uncover a few bugs as well.

* Multiple line notes not displayed properly in indexed notes JTable (probably needs to write a custom cell renderer/editor for that)
* When offering to save changes before switching to a different model, either respect 'Cancel' or don't offer it.
  * Right now, it tells you that you are going to loose your changes and offers Yes, No, Cancel. Cancel currently does the same as No. Obviously not a good thing.
* Deal with zooming issues:
    * It currently doesn't play well with display in the review tab...
* Interaction with BehaviorSpace: until (if ever) model runs play well with BehaviorSpace, using the latter should turn off recording.
* Changing a plot pen's color in the middle of a run doesn't seem to get recorded and/or replayed properly.
* Failing test:
    * There is still the matter of `Diffusion on a Directed Network.nlogo` not passing the mirroring test. The link arrows are not rendered correctly. It has something to do with the use of custom link shapes. I would need to dive back in the guts of the mirroring code (which I haven't touched in while) to fix this. `Link Breed Example` has the same problem though it is not caught by tests because it is [excluded from checksums](https://github.com/NetLogo/NetLogo/commit/dccc71743f2c373f973c7b3ccfc6fcc45b2db2d4).

### High

* document in User Manual

### Medium

* Perspectives in view

### Low

* Drawing layer: add ability to serialize an image inside ImportDrawing action. See discussion at: https://github.com/NetLogo/NetLogo/commit/5f71f122ad54bef540fc30b7f084c41287277750
* output area
* sliders etc (live update on scrub)
* buttons pop up and down
* optimize size of run file for network transmission
* world size & patch size (live update on scrub)
* command center
* optimize size of run file, in-memory.
  * Serialize plotting actions in memory? (Not sure that is worth it.)
* bring back "memory used by runs" meter.
  * The memory used by runs has become harder to calculate since the addition of the frame cache and the sorting of plotting actions. I'm putting this item at the end of the priority list since other changes could make it pointless to tackle this early.
  * A "free memory" meter could also be used in addition to or instead of it.

### Unprioritized items

#### Performance
* A whole bitmap is currently passed as a ReadImage action when using `stamp`. See [discussion on this commit](https://github.com/NetLogo/NetLogo/commit/41754c1914187677d169b3eaba617340da9d653c#commitcomment-2992366).
* Massive drawing layer updates are <s>slow</s> not as fast as they could be. See `Fireworks.nlogo`.
    * This is most probably because a new image is generated for each frame that has drawing actions. I need to find a way to keep an image that is updated in place, but coordinating this with the ability to scrub back and forth is non-trivial.
    * Note: this was made a lot better (as part of [this commit](https://github.com/NetLogo/NetLogo/commit/e248a5464972e905aa4697a75aed5085399c04cf)) by avoiding some unneeded `BufferedImages <-> Array[Byte]` conversions. The above idea could still improve things, but it is now much less needed than it was.
* One possible way to improve the general feeling of responsiveness: delegate frame reconstruction to a background thread, and only ask for a new frame if the previously requested one has finished constructing. This way:
    * even though the interface panel would lag behind, the scrubber cursor wouldn't
    * if a user scrubs all the way to end and back, we might avoid constructing some useless frames located after the final position.

#### Bugs

* Z-Order of widgets.
    * Overlapping widgets currently don't play well with model runs. An example is the Party model, where some monitors are on top of plots. The general solution should involve respecting the z-order of widgets from the model and may require non trivial changes to the review tab's painting code: in the monitor's case, only the value textbox is currently repainted, and widgets other than plots are never repainted. This is probably an issue that should be pushed back until after we have all the widgets updating.

#### Features
* Make interface panel scrollable in the review tab
* show if recording is on or off from the interface tab, maybe by adding something to the header of the review tab. (Aditi)
* add a play button that runs the model run like a movie. Scrubbing is critical to have, but it might also be important to be able to watch it as a movie. (Corey)
* Add "Hide review tab" option to the Tools menu.
* I have a question about what the ideal handling of the following scenario is:  user records some ticks, then turns off recording for a while, and then turns recording on again.  The question i have is, should there be some indication that there is a gap between frames?  i have a strong use case for this ('sandbox' models where the user is constructing a virtual experiment, and then running that experiment), but i need to see how users work with it in real practice. (Corey)
    * Maybe a visual marker along the scrubber?
* Display of decimals for ticks could be more sophisticated than that, e.g.: show decimals only if this run contains non-integer ticks.

### Done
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

### Possible future directions

* add something like HubNet view overrides so you can e.g. follow a particular turtle when replaying
* record more than just the variables that directly affect the view?
* serialization to standard formats such as JSON
* BehaviorSpace integration
* improve performance by making more use of parallel processing? parallel collections, doing stuff on background threads, etc.
 * note also that if the main view was rendered using the view diffs, then the engine wouldn't have to stop while rendering took place
* compress model runs for disk storage and network transmission using http://docs.oracle.com/javase/6/docs/api/java/util/zip/DeflaterOutputStream.html and DeflaterInputStream?
* Suggestion from Firat: add "Record every _n_ ticks" option. Could be useful for huge models that need to run for a long time. Technically non-problematic: that's already what happens if you turn the recording on/off during a single run. Plotting actions would need to accumulate (which they do). Same for drawing layer actions once we have them­.
* build a general API to interact with runs through NetLogo code
* allow loading the state from the current run into the interface
  * (maybe there is a simple way to do this by running something like `export-world` on our `FakeWorld` and then `import-world` in "real" World.)
  * Caveat: only visual state is currently mirrored.
* Suggestion from Christine: it would be really cool to be able to see two runs side-by-side, and compare them.

### Further notes

* it's possible we'll need "plus" and "non-plus" versions (configurable via a property in the JNLP), with some stuff disabled, both deliverable via JWS
* teacher will load all model runs from whole class
  * will this even be possible, RAM-wise?
  * make sure e.g. name collisions aren't fatal
* tab or window?
    * Corey: tab is good
    * <s>Corey: maybe make it tab #3, not #4?## Done</s>
        * The fact that the tab is hidden until requested makes this inconvenient. It would have to insert itself between *Info* and *Code*, and the numbering of these two would change. Tab #4 it is.
* Note from Seth on the plotting rewrite:
  * One of the actions is only there to support the `__plot-pen-hide` and  `__plot-pen-show` primitives which are undocumented and should maybe just be axed.
  * Nicolas: As it stands, these primitives are used in the Gridlock HubNet activity in the model library. Maybe they are not strictly needed there, but this is something to address before/if we ever ax them.