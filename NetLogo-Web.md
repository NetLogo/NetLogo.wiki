NetLogo Web (NLW) is our reimplementation of NetLogo in the browser (utilizing JavaScript and HTML)!

NLW seeks to replace the NetLogo's old browser-based applet, since applets don't work on mobile devices and are a dead technology (see [here](https://github.com/NetLogo/NetLogo/wiki/Applets) for more about applets).

NLW is still very much a work in progress.  It will be a while before it's on par with desktop NetLogo in terms of features, performance, and robustness.

## Try it out!

Visit: [netlogoweb.org](http://netlogoweb.org/)

At this site, you can run many of the Models Library models online, or upload and run your own model.

If you experience problems with NLW, feel free to [let us know](mailto:bugs@ccl.northwestern.edu).

## Development

For more information about the various parts of the project, please see their respective GitHub repositories (and wiki pages in particular):

  * [NetLogo-Headless](https://github.com/NetLogo/NetLogo-Headless/)
    * A trimmed, GUI-free, internally overhauled version of standard NetLogo.  Leveraged by NLW for compiling NetLogo code to intermediate ASTs and for validating the correctness of the NLW compiler and engine.
  * [Tortoise](https://github.com/NetLogo/Tortoise/)
    * Where the underlying magic happens.  Converts NetLogo ASTs to JavaScript code and provides the JavaScript-/CoffeeScript-based simulation engine.
  * [Galapagos](https://github.com/NetLogo/Galapagos/)
    * Provides the web server that hosts Tortoise (reimplementation of NetLogo that runs in the browser) and Beak (the HTML-based NetLogo UI).

Currently back-burnered:
  * [Teletortoise](https://github.com/NetLogo/Teletortoise/)
    * A web server that runs a remote-controlled version of NetLogo-Headless.

Discussion of NLW happens on [netlogo-devel](http://groups.google.com/group/netlogo-devel), and in the comment threads of issues and pull requests in the repositories linked above.

As for funding, the project was developed partially under the umbrella of the NSF-funded [InquirySpace grant](http://concord.org/projects/inquiryspace) with our partners Concord Consortium.

## Inspirations

We would also like to acknowledge the like-minded efforts of the following in-browser simulation environments:

 * [AgentScript](https://github.com/backspaces/agentscript)
 * [AgentBase](http://agentbase.org)
 * [WebLogo](https://bitbucket.org/qiemem/weblogo)
 * [Lab Framework](http://lab.concord.org/interactives.html#interactives/samples/2-simple-gas.json)

## Development status

 * [[Tortoise year 3]] (through August 2015)
 * [[Tortoise year 2]] (through February 2014)
 * [[Tortoise year 1]] (through April 2013)
   * [slide deck](https://docs.google.com/presentation/d/1uaePkjQbj0SKoP-CIlvsnRCuGl_Oi8UW_IGWMSIxWNE/edit?usp=sharing) (February 2013)