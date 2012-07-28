## Model runs

see [[Model runs]]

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