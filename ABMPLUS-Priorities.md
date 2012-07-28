## Model runs

see also [[Model runs]]

for now we're mainly concerned with the fall 2012 implementation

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

## Other stuff besides model runs

### Topics that need to be put in priority order:

* Making a video extension that works (and works with WS)
    * Playback
    * Capture
    * Decide what library to base it on
    * Possibly assign to new person

* Traditional HubNet Client can be run via WebStart
    * to launch from within WISE & join the hubnet session run by the teacher (traditional)
    * prepopulate user name from WISE

* Addressing plot mirroring in HubNet
    * **Example use:**  Headless partsims need this even more critically than normal, since they need 'mirroring' to 
see plots at all.
    * This should have one of the lowest priorities—if not _the_ lowest priority.  While it should really get rewritten at some point, this already seems to work, so we should focus on the things that don't exist/don't work first. --Jason
* Including the Review Tab in WS app
    * Likely very easy
* Allowing the uploading model run annotations through logging or a mechanism like logging
* Making WISE work with WebStart logging
    * Reading student info for logging identification
    * Creating a WISE step that makes use of this
* Allowing models to access images
    * `import-pcolors` or `import-drawing` should be made capable of using URLs 
        * **Example use:** Bug Hunt Camouflage
* Allowing WS app to open files from a URL (`file-open`, etc.) 
    * **Example use:** datasets for bifocal evolution
* Getting 3D View working in the WS app
    * Is this a priority for anyone right now?
* Getting the "Info" tab .md working
* Creating documentation of logging functionality and logging webapp
    * Documentation of _where_ it's running, _how_ to run it, how to handle problems that might arise, etc.
* HubNet...?

### Areas of lower certainty (need more definition)
* Create a log visualization tool
    * Timeline
    * Automatic/custom logging merged
        * What does this mean? --Jason
    * More features to be determined
* Changes to core logging functionality as requested
* Determine how WS app will handle menu items such as "Models Library", "User Manual", etc.
    * Spec
    * Implementation
* Determine how data logged from WS app can be brought into WISE context
    * Spec
    * Implementation

### Area of lower priority (need confirmation that alternative approach works)
* HubNet and WS - this is prioritized low since there is a promising direction in Headless partsims.