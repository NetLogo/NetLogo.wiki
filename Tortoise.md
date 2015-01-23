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

Tortoise development has advanced considerably throughout 2014, but we don't yet have lots of fresh links for the current development version.

This two links, though, should be fairly up to date:

* http://li425-91.members.linode.com:9000/create-standalone, where you can create a standalone version of your own model (assuming the primitives used are supported), or run many of the models in NetLogo's Models Library
* general UI: http://li425-91.members.linode.com:9000/local

(not working? complain to [bugs@ccl.northwestern.edu](mailto:bugs@ccl.northwestern.edu))

In the general UI, once you have selected a model, type `setup` and `go` in the command center to run it. (You can type arbitrary commands in the command center.)

Some outdated links to previous versions follow.

### Older versions

On your computer or mobile device, follow one of these links:

 * sample models: http://ccl.northwestern.edu/tortoise/2013-10-25/
  * includes Ants, B-Z Reaction, Boiling, Climate Change, Fire, Life, Rope, Sandpile, Slime, Termites, Vants, Voting, Wolf Sheep Predation

or one of these:

 * Climate Change (non-editable static page): http://li425-91.members.linode.com:9000/assets/standalones/standalone-climate.html
 * Climate Change embedded in Lab framework: http://tortoise.labframework.org/embeddable.html#interactives/tortoise/global-climate-with-graph.json
 * Climate Change alternate UI with plot: http://li425-91.members.linode.com:9000/assets/standalones/CC-EB.html
 * Ramp Game with CODAP (DataGames replacement): http://is.codap.concord.org/?moreGames=%5B%7B%22name%22:%22Ramp%20Game%22,%22dimensions%22:%7B%22width%22:664,%22height%22:534%7D,%22url%22:%22DataGames/Games/ccl-northwestern/devel/RampGame/rampgame.html%22%7D%5D

Community participation is welcome.

## Development

Work on the Tortoise compiler and engine is happening in the [Tortoise repository on GitHub](https://github.com/NetLogo/Tortoise), including in the [Tortoise issues tracker](https://github.com/NetLogo/Tortoise/issues).

Work on the browser front end is happening on the [master branch](https://github.com/NetLogo/Galapagos/tree/master) in the Galapagos repository.

Discussion of Tortoise is happening on the [netlogo-devel group](http://groups.google.com/group/netlogo-devel), and in the comment threads of issues and pull requests in the NetLogo, Tortoise, and Galapagos repositories.

Development work is partly under the umbrella of the NSF-funded [InquirySpace](http://concord.org/projects/inquiryspace) project with our partners Concord Consortium and KCP Technologies.

## Architecture

see [[Tortoise architecture]]

## Inspirations

These efforts to replicate NetLogo models in CoffeeScript may be useful:

 * AgentScript: https://github.com/backspaces/agentscript (Owen Densmore)
 * WebLogo: https://bitbucket.org/qiemem/weblogo (Bryan Head)

Also relevant, this suite of CoffeeScript and/or JavaScript-based "interactives":

 * Lab: http://lab.concord.org/readme.html (Concord Consortium) — see “Examples” section

Tortoise shares a browser-based front end with Teletortoise. Running a Tortoise model generates a stream of updates in JSON format, the same format used by the [[Model runs]] code and by Teletortoise.

## Building and running

### Tortoise shell

To build Tortoise yourself, first you'll need JDK 8. Check out the Tortoise repo, then to run tests, run `./sbt` then type `test`.

Or, skip the tests and just run `./tortoise.sh` to issue any supported NetLogo commands you like to the interactive "Tortoise shell" (ha ha ha).

All the source code is in `src/{main,test}/scala` and `src/main/coffee`. The main files are `Compiler.scala` and `engine.coffee`.

The tests in `CompilerTests` verify that the compiler produces the expected JavaScript output.

The tests in `org.nlogo.tortoise.dock.*` actually run the generated JavaScript using Nashorn, run the original code in NetLogo, and verify that the results are the same both ways.

Travis-CI runs continuous integration for Tortoise at https://travis-ci.org/NetLogo/Tortoise. A new test run happens whenever code is checked in to the Tortoise repo.

### Tortoise in-browser

On the `master` branch in the Galapagos repo. (Tortoise and Teletortoise share the same server; they are kept separate by having different URLs. Teletortoise is at `/`, Tortoise is at `/local`.)

How to run:
  * Install [SBT](http://www.scala-sbt.org/download.html)
  * Execute `sbt run` in the root of the project from your terminal
  * View it at [http://localhost:9000/local](http://localhost:9000/local) in your browser

## Development status

 * [[Tortoise year 3]] (in progress)
 * [[Tortoise year 2]] (through February 2014)
 * [[Tortoise year 1]] (through April 2013)
   * [slide deck](https://docs.google.com/presentation/d/1uaePkjQbj0SKoP-CIlvsnRCuGl_Oi8UW_IGWMSIxWNE/edit?usp=sharing) (February 2013)