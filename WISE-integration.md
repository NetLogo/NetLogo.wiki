At Northwestern, in the context of our [ABMPLUS](http://ccl.northwestern.edu/abmplus/) grant, we are building support for NetLogo to be used in the context of the [WISE4 environment](https://github.com/WISE-Community/WISE/wiki).

We aim to support both NetLogo applets, and NetLogo running under Java Web Start.  Most of the work is in the JWS option.

## Applet: tech specs

 * open the applet with a specified model
 * the model in the applet should:
   * have access to image files (for use with `import-pcolors` et al)
   * have access to other data files (for use with `file-open`, `file-read` et al)
 * the applet must be able to send logging data and/or files up to the WISE server

## Java Web Start: tech specs

### Core requirements

 * the full NetLogo 5.0 application, including all tabs, will be supported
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
     * which may necessitate supporting the [[abmplus branch]]
 * the application must be able to send logging data and/or files up to a server
   * perhaps through an extension, or some other mechanism
   * perhaps via HTTP POST, or some other mechanism
   * perhaps including log files from NetLogo's logging facility
   * perhaps including annotated model runs from the [Review Tab](https://github.com/NetLogo/ReviewTab)
 * A student can launch a HubNet client
   * probably applet, but maybe Web Start instead
   * it will connect to a HubNet activity running on a teacher's computer
    * in applet case, will teacher computer need to be running integrated web server?
    * or perhaps eventually to a centrally hosted activity, if we end up building that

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

[Concord Consortium](http://www.concord.org/) has delivered numerous curricular projects using Java Web Start and/or applets. We're consulting Concord and some of their [open source projects](http://source.concord.org/) for help with technical details.

## Next steps

 * Jason and Seth:
  * make testbed using local web server (either Mac OS X built-in, or use sbt's jetty support)
  * test `nativelib` tag using JOGL for the 3D view
  * test `nativelib` tag with GoGo extension
  * allow `import-pcolors`, `file-open` and other primitives to use URL's
  * add the Review Tab (and decide what branch to use going forward, `master` or `abmplus`)
  * get rich info tab working again — need to investigate/fix the pegdown/parboiled issue ([#4](https://github.com/NetLogo/NetLogo/issues/4))
   * (they don't work when signed, forcing us to temporarily disable Markdown in the Info tab)
 * Corey:
  * experiment with HTTP POST for file upload
