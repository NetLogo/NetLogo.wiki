Tortoise is the code name for the NetLogo-to-JavaScript compiler and runtime. (It will probably be called something else eventually.)

Tortoise seeks to replace the NetLogo applet, since applets don't work on mobile devices and [are dead technology](https://github.com/NetLogo/NetLogo/wiki/Applets) even on the desktop.

Work on Tortoise is still in its fairly early stages. This will take a while.

Relevant repositories:

  * [NetLogo-Headless](https://github.com/NetLogo/NetLogo-Headless/)
    * A trimmed, GUI-free, extremely modified version of standard NetLogo.  Partially reused by Tortoise for compiling NetLogo code.
  * [Tortoise](https://github.com/NetLogo/Tortoise/)
    * Where the magic happens.  Converts NetLogo ASTs to JavaScript code and provides the JavaScript-/CoffeeScript-based simulation engine.
  * [Galapagos](https://github.com/NetLogo/Galapagos/)
    * Provides the web server that hosts Teletortoise (remotely-running desktop NetLogo), Tortoise (reimplementation of NetLogo that runs in the browser), and Beak (the HTML-based NetLogo UI)

## Try it

Check out the ["create standalone" tool](http://li425-91.members.linode.com:9000/create-standalone) for converting standard NetLogo models into their Tortoise equivalents.

If you experience problems with Tortoise, feel free to [complain to us about it](mailto:bugs@ccl.northwestern.edu).

## Development

Work on the Tortoise compiler and engine is happening in the [Tortoise repository on GitHub](https://github.com/NetLogo/Tortoise), including in the [Tortoise issues tracker](https://github.com/NetLogo/Tortoise/issues).

Work on the browser front end is happening on the [master branch](https://github.com/NetLogo/Galapagos/tree/master) in the Galapagos repository.

Discussion of Tortoise is happening on the [netlogo-devel group](http://groups.google.com/group/netlogo-devel), and in the comment threads of issues and pull requests in the NetLogo, Tortoise, and Galapagos repositories.

Development work is partially under the umbrella of the NSF-funded [InquirySpace](http://concord.org/projects/inquiryspace) project with our partners Concord Consortium and KCP Technologies.

## Inspirations

These efforts to replicate NetLogo models in CoffeeScript may be useful:

 * AgentScript: https://github.com/backspaces/agentscript (Owen Densmore)
 * WebLogo: https://bitbucket.org/qiemem/weblogo (Bryan Head)

Also relevant, this suite of CoffeeScript and/or JavaScript-based "interactives":

 * Lab: http://lab.concord.org/readme.html (Concord Consortium) — see “Examples” section

Tortoise shares a browser-based front end with Teletortoise. Running a Tortoise model generates a stream of updates in JSON format, the same format used by the [[Model runs]] code and by Teletortoise.

## Development status

 * [[Tortoise year 3]] (in progress)
 * [[Tortoise year 2]] (through February 2014)
 * [[Tortoise year 1]] (through April 2013)
   * [slide deck](https://docs.google.com/presentation/d/1uaePkjQbj0SKoP-CIlvsnRCuGl_Oi8UW_IGWMSIxWNE/edit?usp=sharing) (February 2013)