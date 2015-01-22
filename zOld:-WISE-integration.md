(This page is incredibly obsolete.  It refers to some seedling thoughts of ours from early 2012—thoughts that quickly became outdated.  WISE integration was important for us, but, rather than tightly binding ourselves to WISE, we just produced a very general [Web Extension](https://github.com/NetLogo/Web-Extension).  Either way, the relevant project for this (ABMPLUS/ModelSim) has come and gone, so stress for specific integration with WISE has, as well.  However, we still regularly talk with the fine folks on the WISE team and work with them in helping our two projects to thrive together.)

At Northwestern, in the context of our [ABMPLUS](http://ccl.northwestern.edu/abmplus/) grant (aka ModelSim), we are building support for NetLogo to be used in the context of the [WISE4 environment](https://github.com/WISE-Community/WISE/wiki).

The NetLogo applet has previously been integrated into the WISE4 environment, but we have decided that our activities will not use applets at all, but will use Java Web Start instead.

## Java Web Start: tech specs

### Core requirements

 * the full NetLogo 5.x application, including all tabs, will be supported
 * the application will be configurable by the server providing the JNLP file
   * to open the app with a specified model
   * for a model to have access to image files (for use with `import-pcolors` et al)
   * for a model to have access to other data files (for use with `file-open`, `file-read` et al)
 * extensions will work
   * even if they require native libraries
   * the GoGo extension in particular should work
   * the QTJ extension (or a successor based on a different library?0 should also work
 * plugins will work
   * including the [Review Tab](https://github.com/NetLogo/ReviewTab) plugin
     * which may necessitate supporting the [[abmplus branch]], or whatever branch this work ends up on
 * the application must be able to send logging data and/or files up to a server
   * perhaps through an extension, or some other mechanism
   * perhaps via HTTP POST, or some other mechanism
   * perhaps including log files from NetLogo's logging facility
   * perhaps including annotated model runs from the [Review Tab](https://github.com/NetLogo/ReviewTab)
 * A student can launch a HubNet client via Web Start
   * it will connect to a HubNet activity running on a teacher's computer
   * in a later phase of the project, we hope to replace the Web Start client with an in-browser, HTML5/JavaScript-based client

### Java Web Start: would be nice

We might also eventually support:

 * 3D view
 * NetLogo 3D
 * Models Library
 * User Manual

## Status

Preliminary work is happening:

 * on the [signedjars branch](https://github.com/NetLogo/NetLogo/tree/signedjars) in this repository
 * on a trial WISE server at Northwestern, http://abmplus.tech.northwestern.edu:8080/webapp/
 * in the [SimServer repository](https://github.com/NetLogo/SimServer)

[Concord Consortium](http://www.concord.org/) has delivered numerous curricular projects using Java Web Start and/or applets. We're consulting Concord and some of their [open source projects](http://source.concord.org/) for help with technical details.

## Next steps

 * Jason:
  * make testbed using local web server (either Mac OS X built-in, or use sbt's jetty support)
  * test `nativelib` tag using JOGL for the 3D view
  * test `nativelib` tag with GoGo extension
  * add the Review Tab (and decide what branch to use going forward, `modelruns` or `abmplus`)
 * Corey:
  * experiment with HTTP POST for file upload
