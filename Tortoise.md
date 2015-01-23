Tortoise is the transient codename for our reimplementation of NetLogo in the browser (utilizing JavaScript and HTML).

Tortoise seeks to replace the NetLogo's old browser-based applet, since applets don't work on mobile devices and are a dead technology (see [here](https://github.com/NetLogo/NetLogo/wiki/Applets) for more about applets).

Tortoise is still very much a work in progress.  It will be a while before it's on par with desktop NetLogo in terms of features, performance, and robustness.

## Try It Out!

The thing that most people are interested in is the "create standalone" tool, which converts standard NetLogo models into their Tortoise equivalents.  [Try it out!](http://li425-91.members.linode.com:9000/create-standalone)  If you experience problems with Tortoise, feel free to [complain to us about it](mailto:bugs@ccl.northwestern.edu).

## Development

For more information about the various parts of the project, please see their respective GitHub repositories (and wiki pages in particular):

  * [NetLogo-Headless](https://github.com/NetLogo/NetLogo-Headless/)
    * A trimmed, GUI-free, internally overhauled version of standard NetLogo.  Partially leveraged by Tortoise for compiling NetLogo code to intermediate ASTs.
  * [Tortoise](https://github.com/NetLogo/Tortoise/)
    * Where the magic happens.  Converts NetLogo ASTs to JavaScript code and provides the JavaScript-/CoffeeScript-based simulation engine.
  * [Galapagos](https://github.com/NetLogo/Galapagos/)
    * Provides the web server that hosts Teletortoise (remotely-running desktop NetLogo), Tortoise (reimplementation of NetLogo that runs in the browser), and Beak (the HTML-based NetLogo UI).

Discussion of Tortoise happens on [netlogo-devel](http://groups.google.com/group/netlogo-devel), and in the comment threads of issues and pull requests in the repositories linked above.

As for funding, the project is developed partially under the umbrella of the NSF-funded [InquirySpace grant](http://concord.org/projects/inquiryspace) with our partners Concord Consortium.

## Inspirations

These efforts to replicate NetLogo models in CoffeeScript may be useful:

 * [AgentScript](https://github.com/backspaces/agentscript)
 * [WebLogo](https://bitbucket.org/qiemem/weblogo)
 * [Lab](http://lab.concord.org/interactives.html#interactives/samples/2-simple-gas.json)

Tortoise shares a browser-based front end with Teletortoise. Running a Tortoise model generates a stream of updates in JSON format, the same format used by the [[Model runs]] code and by Teletortoise.

## Development status

 * [[Tortoise year 3]] (in progress)
 * [[Tortoise year 2]] (through February 2014)
 * [[Tortoise year 1]] (through April 2013)
   * [slide deck](https://docs.google.com/presentation/d/1uaePkjQbj0SKoP-CIlvsnRCuGl_Oi8UW_IGWMSIxWNE/edit?usp=sharing) (February 2013)