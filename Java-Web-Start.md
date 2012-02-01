At Northwestern, in the context of our [ABMPLUS](http://ccl.northwestern.edu/abmplus/) grant, we are building support for NetLogo to be downloaded and launched through Java Web Start.

## Context
 * This work is directed toward integration with the WISE4 environment, 
https://github.com/WISE-Community/WISE/wiki

## Tech specs

### Core requirements

 * the full NetLogo 5.0 application, including all tabs, will be supported
 * the application will be configurable by the server providing the JNLP file
   * to open the app with a specified model
   * for a model to have access to image files (for use with `import-pcolors` et al)
   * for a model to have access to other data files (for use with `file-open`, `file-read` et al)
 * extensions will work
   * even if they require native libraries
   * the GoGo extension in particular should work
   * the QTJ extension should also work
 * plugins will work
   * including the [Review Tab](https://github.com/NetLogo/ReviewTab) plugin
     * which may necessitate supporting the [[abmplus branch]]
 * the application must be able to send files up to a server
   * perhaps through an extension, or some other mechanism
   * perhaps via HTTP POST, or some other mechanism
   * perhaps including log files from NetLogo's logging facility
   * perhaps including annotated model runs from the [Review Tab](https://github.com/NetLogo/ReviewTab)
* A student can launch a HubNet client (applet or webstart) which will connect to a HubNet activity running on a teacher's computer (with the same reliability / lack-of-reliability that is experienced with the standalone HubNet client application.)

### Would be nice

We might also eventually support:

 * 3D view
 * NetLogo 3D
 * Models Library
 * User Manual

## Status

Preliminary work is happening:

 * on the [signedjars branch](https://github.com/NetLogo/NetLogo/tree/signedjars) in this repository
 * on a trial Moodle server at Northwestern, http://moodleccl.tech.northwestern.edu/nlogo_ws/
  * perhaps soon also on a trial [WISE](http://wise.berkeley.edu/) server

[Concord Consortium](http://www.concord.org/) has delivered numerous curricular projects using Java Web Start. We're consulting Concord and some of their [open source projects](http://source.concord.org/) for help with technical details.

## Next steps

 * Seth:
  * make testbed using local web server (either OS X built-in, or use sbt's jetty support)
   * need a way to show work in progress to whole group
    * just continue using moodleccl?
    * plenty of other servers available (monk2, etc)
  * test `nativelib` tag using JOGL for the 3D view
  * test `nativelib` tag with GoGo extension
  * allow `import-pcolors`, `file-open` and other primitives to use URL's
  * add the Review Tab (and decide what branch to use going forward, `master` or `abmplus`)
  * get rich info tab working again — need to investigate/fix the pegdown/parboiled issue ([#4](https://github.com/NetLogo/NetLogo/issues/4))
   * (they don't work when signed, forcing us to temporarily disable Markdown in the Info tab)
 * Corey:
  * experiment with HTTP POST for file upload
