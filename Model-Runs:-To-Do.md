This page lists what's left to do on [[Model Runs]], what could possibly maybe be done in the future and part of what has been done in the past. Model Runs users should feel free to modify this page if needed, but we will be progressively transitioning to regular GitHub issues, so if you find a bug, please [fill out a ticket](https://github.com/NetLogo/NetLogo/issues/new).

You can also take a look at the already [[done stuff on Model Runs]].

## High Priority

* document in User Manual (including important known issues)

## Medium Priority

* A whole bitmap is currently passed as a ReadImage action when using `stamp`. See [discussion on this commit](https://github.com/NetLogo/NetLogo/commit/41754c1914187677d169b3eaba617340da9d653c#commitcomment-2992366).
* Perspectives in view
* Changing a plot pen's color in the middle of a run doesn't seem to get recorded and/or replayed properly.
* gray out and/or omit widgets that don't live update, or something? make it so it isn't actively misleading, at least

## Low Priority

* Multiple line notes not displayed properly in indexed notes JTable (probably needs to write a custom cell renderer/editor for that)
* Deal with zooming issues:
 * It currently doesn't play well with display in the review tab...
* Failing test:
 * There is still the matter of `Diffusion on a Directed Network.nlogo` not passing the mirroring test. The link arrows are not rendered correctly. It has something to do with the use of custom link shapes. I would need to dive back in the guts of the mirroring code (which I haven't touched in while) to fix this. `Link Breed Example` has the same problem though it is not caught by tests because it is [excluded from checksums](https://github.com/NetLogo/NetLogo/commit/dccc71743f2c373f973c7b3ccfc6fcc45b2db2d4).
* Drawing layer: add ability to serialize an image inside ImportDrawing action. See discussion at: https://github.com/NetLogo/NetLogo/commit/5f71f122ad54bef540fc30b7f084c41287277750
* add `run:add-annotation` primitive? (See: https://groups.google.com/forum/#!topic/netlogo-devel/0nPk6G8siMs)
* live update of additional widget types:
 * output area
 * sliders etc (live update on scrub)
 * buttons pop up and down
* optimize size of run file for network transmission
* world size & patch size (live update on scrub)
* command center (i.e, capture the inputs/outputs from the Command Center; "command center history" tab in review tab)
* optimize size of run file, in-memory.
  * Serialize plotting actions in memory? (Not sure that is worth it.)
* Add "free memory" meter.
* Massive drawing layer updates are <s>slow</s> not as fast as they could be. See `Fireworks.nlogo`.
    * This is most probably because a new image is generated for each frame that has drawing actions. I need to find a way to keep an image that is updated in place, but coordinating this with the ability to scrub back and forth is non-trivial.
    * Note: this was made a lot better (as part of [this commit](https://github.com/NetLogo/NetLogo/commit/e248a5464972e905aa4697a75aed5085399c04cf)) by avoiding some unneeded `BufferedImages <-> Array[Byte]` conversions. The above idea could still improve things, but it is now much less needed than it was.
* One possible way to improve the general feeling of responsiveness: delegate frame reconstruction to a background thread, and only ask for a new frame if the previously requested one has finished constructing. This way:
    * even though the interface panel would lag behind, the scrubber cursor wouldn't
    * if a user scrubs all the way to end and back, we might avoid constructing some useless frames located after the final position.
* Z-Order of widgets.
    * Overlapping widgets currently don't play well with model runs. An example is the Party model, where some monitors are on top of plots. The general solution should involve respecting the z-order of widgets from the model and may require non trivial changes to the review tab's painting code: in the monitor's case, only the value textbox is currently repainted, and widgets other than plots are never repainted. This is probably an issue that should be pushed back until after we have all the widgets updating.

## Possible New Features / Future Improvements
* Make interface panel scrollable in the review tab
* show if recording is on or off from the interface tab, maybe by adding something to the header of the review tab. (Aditi)
* add a play button that runs the model run like a movie. Scrubbing is critical to have, but it might also be important to be able to watch it as a movie. (Corey)
* Add "Hide review tab" option to the Tools menu.
* I have a question about what the ideal handling of the following scenario is:  user records some ticks, then turns off recording for a while, and then turns recording on again.  The question i have is, should there be some indication that there is a gap between frames?  i have a strong use case for this ('sandbox' models where the user is constructing a virtual experiment, and then running that experiment), but i need to see how users work with it in real practice. (Corey)
    * Maybe a visual marker along the scrubber?
* Display of decimals for ticks could be more sophisticated than that, e.g.: show decimals only if this run contains non-integer ticks.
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

## New stuff that came up with Corey (to prioritize later)

* If you switch between two runs from the same model, you keep your position in the run. If it's different models, you don't.

## Further Notes

* Note from Seth on the plotting rewrite:
  * One of the actions is only there to support the `__plot-pen-hide` and  `__plot-pen-show` primitives which are undocumented and should maybe just be axed.
  * Nicolas: As it stands, these primitives are used in the Gridlock HubNet activity in the model library. Maybe they are not strictly needed there, but this is something to address before/if we ever ax them.