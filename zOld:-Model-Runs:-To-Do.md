While there's some gray area here, this page is currently being considered obsolete, as the Model Runs functionality really hasn't been worked on in earnest since early 2014.

This page lists what's left to do on [[Model Runs]], what could possibly maybe be done in the future and part of what has been done in the past. Model Runs users should feel free to modify this page if needed, but we will be progressively transitioning to regular GitHub issues, so if you find a bug, please [fill out a ticket](https://github.com/NetLogo/NetLogo/issues/new).

You can also take a look at the already [[zOld: done stuff on Model Runs]].

# Non-critical Bugs

* Multiple line notes not displayed properly in indexed notes JTable (probably needs to write a custom cell renderer/editor for that)
* Not sure how to reproduce yet, but after editing a note in the separate window and trying to edit again, we got an index of bounds exception)
* If you switch between two runs from the same model, you keep your position in the run. If it's different models, you don't.
* General notes textbox does not wrap at word boundaries.
* The button for deleting notes (![](https://raw.github.com/NetLogo/NetLogo/modelruns/resources/images/delete.gif)) should ask for confirmation.

# New Features - for sure

* Multiple notes for the same frame should be allowed
  * (it's already possible to do that with `runs:add-annotation` so the interface should be consistent with that)
* Add "free memory" meter.
* I have a question about what the ideal handling of the following scenario is:  user records some ticks, then turns off recording for a while, and then turns recording on again.  The question i have is, should there be some indication that there is a gap between frames?  i have a strong use case for this ('sandbox' models where the user is constructing a virtual experiment, and then running that experiment), but i need to see how users work with it in real practice. (Corey)
    * Maybe a visual marker along the scrubber?
* Perspectives in view
  * add something like HubNet view overrides so you can e.g. follow a particular turtle when replaying
* Expose full API for building potential extension
  * there already exists a crude extension with the `runs:add-annotation` primitive: https://github.com/NetLogo/Runs-Extension
  * other possible primitives: add general note, add note at specific tick, show review tab, start and stop recording, read annotations
* world size & patch size (live update on scrub) (Does this make sense, or is a new run started when world is resized?)
* command center (i.e, capture the inputs/outputs from the Command Center; "command center history" tab in review tab; maybe new type of Actions)
* Mirror input box widget
  * This one is tricky because the painting code is tangled with user interactions and the fact that there may be different kinds of inputs makes it even harder. Also, it's almost unused in the model library.

# New Features - maybe one day

* show if recording is on or off from the interface tab, maybe by adding something to the header of the review tab. (Aditi)
* Display of decimals for ticks could be more sophisticated than that, e.g.: show decimals only if this run contains non-integer ticks.
* Add "Hide review tab" option to the Tools menu.
* allow loading the state from the current run into the interface
  * (maybe there is a simple way to do this by running something like `export-world` on our `FakeWorld` and then `import-world` in "real" World.)
  * Caveat: only visual state is currently mirrored.
* Suggestion from Firat: add "Record every _n_ ticks" option. Could be useful for huge models that need to run for a long time. Technically non-problematic: that's already what happens if you turn the recording on/off during a single run. Plotting actions would need to accumulate (which they do). Same for drawing layer actions once we have them­.
* add a play button that runs the model run like a movie. Scrubbing is critical to have, but it might also be important to be able to watch it as a movie. (Corey)

# Other improvements

* optimize size of run file, in-memory and/or on disk
  * Serialize plotting actions in memory? (Not sure that is worth it.)
  * compress model runs for disk storage and network transmission using http://docs.oracle.com/javase/6/docs/api/java/util/zip/DeflaterOutputStream.html and DeflaterInputStream?
* Massive drawing layer updates are <s>slow</s> not as fast as they could be. See `Fireworks.nlogo`.
    * This is most probably because a new image is generated for each frame that has drawing actions. I need to find a way to keep an image that is updated in place, but coordinating this with the ability to scrub back and forth is non-trivial.
    * Note: this was made a lot better (as part of [this commit](https://github.com/NetLogo/NetLogo/commit/e248a5464972e905aa4697a75aed5085399c04cf)) by avoiding some unneeded `BufferedImages <-> Array[Byte]` conversions. The above idea could still improve things, but it is now much less needed than it was.
* One possible way to improve the general feeling of responsiveness: delegate frame reconstruction to a background thread, and only ask for a new frame if the previously requested one has finished constructing. This way:
    * even though the interface panel would lag behind, the scrubber cursor wouldn't
    * if a user scrubs all the way to end and back, we might avoid constructing some useless frames located after the final position.
* improve performance by making more use of parallel processing? parallel collections, doing stuff on background threads, etc.
 * note also that if the main view was rendered using the view diffs, then the engine wouldn't have to stop while rendering took place

# Engine Improvements (affecting both NetLogo and Teletortoise)

* Changing a plot pen's color in the middle of a run doesn't seem to get recorded and/or replayed properly.
* Drawing layer: add ability to serialize an image inside ImportDrawing action. See discussion at: https://github.com/NetLogo/NetLogo/commit/5f71f122ad54bef540fc30b7f084c41287277750
* A whole bitmap is currently passed as a ReadImage action when using `stamp`. See [discussion on this commit](https://github.com/NetLogo/NetLogo/commit/41754c1914187677d169b3eaba617340da9d653c#commitcomment-2992366).
* Note from Seth on the plotting rewrite:
  * One of the actions is only there to support the `__plot-pen-hide` and  `__plot-pen-show` primitives which are undocumented and should maybe just be axed.
  * Nicolas: As it stands, these primitives are used in the Gridlock HubNet activity in the model library. Maybe they are not strictly needed there, but this is something to address before/if we ever ax them.
* Allow mirroring full state (not just visual)
