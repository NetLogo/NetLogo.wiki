The NetLogo devel team at Northwestern is making model runs be artifacts that can be recorded, replayed, saved to disk, emailed, etc.

## How to run it

Development work is happening on the `modelruns` and `runsgui` branches. The former is headless only, the latter has a GUI.

Here's how to build and run the `runsgui` branch:

```text
% git clone -b runsgui git://github.com/NetLogo/NetLogo.git nl.runsgui
% cd nl.runsgui
% git submodule update --init
% ./sbt all
% ./sbt run
```

The last command should launch the GUI.  It's also the only command you need to repeat in order to launch it again.

Review tab is third.  Recording of model runs is automatic.

Note that `runsgui` is branched off the `core` branch, so not all NetLogo features are present.  For example, you'll probably notice right away that the Models Library dialog is missing.  But you can open models with e.g.  `___fire` (three underscores), or just use File —> Open.

Having trouble? Ask questions on [netlogo-devel](http://groups.google.com/group/netlogo-devel).

## To do

for now we're mainly concerned with the fall 2012 ABM+ implementation

how bad would it be if model runs this fall didn't have...?

in descending priority (within sections too, not just a broad 3-level classification), we need:

✓ = “done” = initial support up and running (take with grain of salt)  
~ = headless only, GUI to come  
!! = coming soon

### Very high

* ✓ model run records to memory
* ✓ GUI: scrubber with view and tick counter
* ✓ GUI: static export-interface snapshot from tick 0 (so settings are visible)
* !! model runs in memory are serialized to save RAM
* !! save to disk
* !! load from disk (headless only, for testing purposes)

### High

* save to server (WISE? some Play server we build?)
* HubNet-compatible (can record HubNet activities)
* Java Web Start

### Upper Medium

* ✓ breeds
* ✓ drawing layer
* ✓ links (BEAGLE)
* ✓ labels
* ~ sliders etc (state on setup only)
* ~ plotting (final state)
* ~ plotting (all intermediate states too)

### Lower Medium

* annotation: numbered bookmarks on ticks of interests
* multiple model runs from *current* model remain in memory and accessible
* multiple model runs from *previous* models opened remain in memory and accessible
* load saved runs into GUI
* monitors
* annotation: add text to bookmarks
* perspectives

### Low

* naming of runs
* output area
* sliders etc (live update on scrub)
* buttons pop up and down
* world size & patch size (live update on scrub)
* command center

### Possible future directions

* add something like HubNet view overrides so you can e.g. follow a particular turtle when replaying
* record more than just the variables that directly affect the view?
* serialization to standard formats such as JSON

### Further notes

* it's possible we'll need "plus" and "non-plus" versions (configurable via a property in the JNLP), with some stuff disabled, both deliverable via JWS
* teacher will load all model runs from whole class
  * will this even be possible, RAM-wise?
  * make sure e.g. name collisions aren't fatal
* tab or window?
 * Corey: tab is good
 * Corey: maybe make it tab #3, not #4?
* model file included in save?
 * yes, very desirable
 * fortunately, probably trivial.