Tortoise is the code name for the NetLogo-to-JavaScript compiler and runtime. (It will probably be called something else eventually.)

Tortoise seeks to replace the NetLogo applet, since applets don't work on mobile devices and [are a dying technology](https://github.com/NetLogo/NetLogo/wiki/Applets) even on the desktop.

Work on Tortoise is still in its early stages. This will take a while.

See also [Galapagos/Teletortoise](https://github.com/NetLogo/Galapagos/wiki).

## Try it

On your computer or mobile device, follow one of these links:

 * sample models: http://ccl.northwestern.edu/tortoise/2013-10-25/
  * includes Ants, B-Z Reaction, Boiling, Climate Change, Fire, Life, Rope, Sandpile, Slime, Termites, Vants, Voting, Wolf Sheep Predation
 * general UI: http://li425-91.members.linode.com:9000/local

or one of these:

 * Wolf-Sheep Predation (editable code): http://li425-91.members.linode.com:9000/wolfsheep
 * Climate Change (editable code): http://li425-91.members.linode.com:9000/climate
 * Climate Change (non-editable static page): http://li425-91.members.linode.com:9000/assets/standalones/standalone-climate.html
 * Climate Change embedded in Lab framework: http://tortoise.labframework.org/embeddable.html#interactives/tortoise/global-climate-with-graph.json
 * Climate Change alternate UI with plot: http://li425-91.members.linode.com:9000/assets/standalones/CC-EB.html

(not working? complain to [bugs@ccl.northwestern.edu](mailto:bugs@ccl.northwestern.edu))

In the general UI, the Climate Change model is preloaded; type `setup` and `go` in the command center to run it. You can pick a different model from the menu at the top, but most models don't work yet. You can type arbitrary commands in the command center, too, though the supported subset of the NetLogo language is still fairly small.

Also of interest:  from http://li425-91.members.linode.com:9000/create-standalone you can create a standalone version of any model (assuming the primitives used are supported).

## License

Tortoise is open-source software under a GPL license, just like the rest of NetLogo. ([license details](https://github.com/NetLogo/NetLogo/blob/master/LICENSE))

Community participation is welcome.

## Development

Work on the Tortoise compiler and engine is happening in the [Tortoise repository on GitHub](https://github.com/NetLogo/Tortoise), including in the [Tortoise issues tracker](https://github.com/NetLogo/Tortoise/issues).

Work on the browser front end is happening on the [master branch](https://github.com/NetLogo/Galapagos/tree/master) in the Galapagos repository.

Discussion of Tortoise is happening on the [netlogo-devel group](http://groups.google.com/group/netlogo-devel), and in the comment threads of issues and pull requests in the NetLogo, Tortoise, and Galapagos repositories.

Development work is partly under the umbrella of the NSF-funded [InquirySpace](http://concord.org/projects/inquiryspace) project with our partners Concord Consortium and KCP Technologies.

## Architecture

The Tortoise compiler is written in Scala 2.10 and reuses the early phases of the existing NetLogo compiler.

Since the compiler only runs on the JVM, compilation can't happen in the browser. It must happen ahead of time, or if the on-the-fly compilation is needed, it must happen server-side. (In the long run, it might become possible to compile Scala to JavaScript, in which case compilation could happen in the browser again. And/or, we might also eventually build a desktop app that bundles a JavaScript-based client with a JVM-based “server” that actually runs locally behind the scenes.)

The runtime is written in CoffeeScript. (We are also exploring the possibility of switching to a different “alt-JS” language.) These efforts to replicate NetLogo models in CoffeeScript should be useful:

 * AgentScript: https://github.com/backspaces/agentscript (Owen Densmore)
 * WebLogo: https://bitbucket.org/qiemem/weblogo (Bryan Head)

Also relevant, this suite of CoffeeScript and/or JavaScript-based "interactives":

 * Lab: http://lab.concord.org/readme.html (Concord Consortium) — see “Examples” section

Tortoise shares a browser-based front end with Teletortoise. Running a Tortoise model generates a stream of updates in JSON format, the same format used by the [[Model runs]] code and by Teletortoise.

For now the compiler generates JavaScript directly. (We're also considering generating CoffeeScript instead, then compiling that to JavaScript.)

We aim to generate JavaScript code that will run in modern browsers. For testing purposes during development, we're using [Rhino](https://developer.mozilla.org/en-US/docs/Rhino) to run the JavaScript. (We may eventually replace Rhino with [Nashorn](http://openjdk.java.net/projects/nashorn/), since Nashorn should be faster and support newer versions of JavaScript.)

## Building and running

### Tortoise shell

To build Tortoise yourself, first you'll need JDK 7. Check out the Tortoise repo, then to run tests, run `./sbt` then type `test`.

Or, skip the tests and just run `./tortoise.sh` to issue any supported NetLogo commands you like to the interactive "Tortoise shell" (ha ha ha).

All the source code is in `src/{main,test}/org/nlogo/tortoise` and `src/main/coffee`. The main files are `Compiler.scala` and `engine.coffee`.

The tests in `CompilerTests` verify that the compiler produces the expected JavaScript output.

The tests in `org.nlogo.tortoise.dock.*` actually run the generated JavaScript using Rhino, run the original code in NetLogo, and verify that the results are the same both ways.

Travis-CI runs continuous integration for Tortoise at https://travis-ci.org/NetLogo/Tortoise. A new test run happens whenever code is checked in to the Tortoise repo.

### Tortoise in-browser

On the `master` branch in the Galapagos repo. (Tortoise and Teletortoise share the same server; they are kept separate by having different URLs. Teletortoise is at `/`, Tortoise is at `/local`.)

How to run: install Play 2.2.1, then `play run`, then visit [http://localhost:9000/local](http://localhost:9000/local) in your browser.

## Development status

a short slide deck summarizing our progress on Tortoise (as of February 2013) is here:

 * https://docs.google.com/presentation/d/1uaePkjQbj0SKoP-CIlvsnRCuGl_Oi8UW_IGWMSIxWNE/edit?usp=sharing

a longer report on our progress as of April 2013 is here:

 * [[Tortoise year 1]]

and a probably somewhat out of date summary of progress since then:

 * [[Tortoise year 2]] (completed)
 * [[Tortoise year 3]] (in progress)