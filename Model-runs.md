The NetLogo devel team at Northwestern is making model runs be artifacts that can be recorded, replayed, saved to disk, emailed, etc.

This support exists both headless and in the NetLogo GUI.

It isn't connected to BehaviorSpace (for now) and (for now) only records visible state not the complete world state.

## How to run it (snapshot)

installers built August 9, 2012 are available from:  
http://ccl.northwestern.edu/netlogo/5.1.0-M1/

## How to run it (compile from source)

Development work is happening on the [modelruns](https://github.com/NetLogo/NetLogo/commits/modelruns) branch.

Here's how to build and run the branch:

```text
% git clone -b modelruns git://github.com/NetLogo/NetLogo.git nl.modelruns
% cd nl.modelruns
% git submodule update --init
% ./sbt all
% ./sbt run
```

The last command should launch the GUI.  It's also the only command you need to repeat in order to launch it again.

Note the new Review tab in the GUI.  Recording is on by default, but there's a checkbox to turn it off.

Having trouble? Ask questions on [netlogo-devel](http://groups.google.com/group/netlogo-devel).

## To do

for now we're mainly concerned with the fall 2012 ABM+ implementation

how bad would it be if model runs this fall didn't have...?

in descending priority (within sections too, not just a broad 3-level classification), we need:

✓ = “done” = initial support up and running (take with grain of salt)  
!! = coming soon

### Very high

* ✓ model run records to memory
* ✓ GUI: scrubber with view and tick counter
* ✓ GUI: static export-interface snapshot from tick 0 (so settings are visible)
* ✓ model runs in memory are serialized to save RAM
* ✓ recording optional (in case it causes problems)
* ✓ save to disk

### High

* ✓ HubNet-compatible (can record HubNet activities)
* ✓ load saved runs into GUI
* ✓ model file included in saved run
* merge onto master
  * need to hide tab and turn off recording until it's requested from Tools menu
* save to server (WISE? some Play server we build?)
* Java Web Start

### Upper Medium

* ✓ breeds
* ✓ drawing layer (inefficiently)
* ✓ links (BEAGLE)
* ✓ labels
* ✓ sliders etc (state on setup only)
* ✓ tick counter support (don't assume frames = ticks)
* plotting (final state)
* plotting (all intermediate states too)
* drawing layer (efficiently)

### Lower Medium

* text field for free entry of notes/annotations
* annotations: attached numbered bookmarks with text to ticks of interests
* multiple model runs from *current* model remain in memory and accessible
* monitors
* improve performance of (reverse) scrubbing / add big-step-forward, big-step-back buttons
* multiple model runs from *previous* models opened remain in memory and accessible
* perspectives

### Low

* naming of runs
* output area
* sliders etc (live update on scrub)
* buttons pop up and down
* optimize size of run file for network transmission
* world size & patch size (live update on scrub)
* command center
* optimize size of run file, in-memory.

### Possible future directions

* add something like HubNet view overrides so you can e.g. follow a particular turtle when replaying
* record more than just the variables that directly affect the view?
* serialization to standard formats such as JSON
* BehaviorSpace integration
* improve performance by making more use of parallel processing? parallel collections, doing stuff on background threads, etc.
 * note also that if the main view was rendered using the view diffs, then the engine wouldn't have to stop while rendering took place
* compress model runs for disk storage and network transmission using http://docs.oracle.com/javase/6/docs/api/java/util/zip/DeflaterOutputStream.html and DeflaterInputStream?

### Further notes

* it's possible we'll need "plus" and "non-plus" versions (configurable via a property in the JNLP), with some stuff disabled, both deliverable via JWS
* teacher will load all model runs from whole class
  * will this even be possible, RAM-wise?
  * make sure e.g. name collisions aren't fatal
* tab or window?
 * Corey: tab is good
 * Corey: maybe make it tab #3, not #4?