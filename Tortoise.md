Tortoise is the code name for the NetLogo-to-JavaScript compiler and runtime. (It will probably be called something else eventually.)

Tortoise seeks to replace the NetLogo applet, since applets don't work on mobile devices and are a dying technology even on the desktop.

Work on Tortoise is still in its early stages. This will take a while.

See also [Teletortoise](https://github.com/NetLogo/Teletortoise/wiki).

## Try it

On your desktop or laptop computer, press:

[![go_button1.png](https://f.cloud.github.com/assets/161079/4045/c1b9c474-42f2-11e2-81ff-83ffb6402a5b.png)](http://li425-91.members.linode.com:9000/local)

iOS support? Not right now, unless https://github.com/NetLogo/Teletortoise/issues/55 has been fixed

Android support? Presumably eventually

(not working? complain to [bugs@ccl.northwestern.edu](mailto:bugs@ccl.northwestern.edu))

The Termites model is preloaded; type `setup` and `go` in the command center to run it.

You can also type arbitrary commands in the command center, though the supported subset of the NetLogo language is still quite small.

## License

Tortoise is open-source software under a GPL license, just like the rest of NetLogo. ([license details](https://github.com/NetLogo/NetLogo/blob/master/LICENSE))

Community participation is welcome.

## Development

Work on the Tortoise compiler and engine is happening on the [tortoise branch](https://github.com/NetLogo/NetLogo/tree/tortoise) in the main NetLogo repository. The code is in the `org.nlogo.tortoise` package.

Work on the Tortoise browser front end is happening on the [master branch](https://github.com/NetLogo/Teletortoise/tree/master) in the Teletortoise repository.

Discussion of Tortoise is happening on the [netlogo-devel group](http://groups.google.com/group/netlogo-devel).

Development work is partly under the umbrella of the NSF-funded [InquirySpace](http://concord.org/projects/inquiryspace) project with our partners Concord Consortium and KCP Technologies.

## Architecture

The Tortoise compiler is written in Scala 2.10 and reuses the early phases of the existing NetLogo compiler.

Since the compiler only runs on the JVM, compilation can't happen in the browser. It must happen ahead of time, or if the on-the-fly compilation is needed, it must happen server-side. (In the long run, it might become possible to compile Scala to JavaScript, in which case compilation could happen in the browser again. And/or, we might also eventually build a desktop app that bundles a JavaScript-based client with a JVM-based “server” that actually runs locally behind the scenes.)

The runtime is written in CoffeeScript. These efforts to replicate NetLogo models in CoffeeScript should be useful:

 * AgentScript: https://github.com/backspaces/agentscript (Owen Densmore)
 * WebLogo: https://bitbucket.org/qiemem/weblogo (Bryan Head)

Also relevant, this suite of CoffeeScript and/or JavaScript-based "interactives":

 * Lab: http://lab.concord.org/readme.html (Concord Consortium) — see “Examples” section

Eventually Tortoise will share a browser-based front end with Teletortoise. Running a Tortoise model will generate a stream of updates in JSON format, the same format used by the [[Model runs]] code and by Teletortoise.

For now the compiler generates JavaScript directly. (We're also considering generating CoffeeScript instead, then compiling that to JavaScript.)

We aim to generate JavaScript code that will run in modern browsers. For testing purposes during development, we're using [Rhino](https://developer.mozilla.org/en-US/docs/Rhino) to run the JavaScript. (We may eventually replace Rhino with [Nashorn](http://openjdk.java.net/projects/nashorn/), since Nashorn should be faster and support newer versions of JavaScript.)

## Building and running

### Tortoise shell

Tortoise isn't yet separate from the rest of NetLogo, so the build instructions are the same as NetLogo's, just on the `tortoise` branch. See [[Building]].

All the source code is in `headless/src/{main,test}/org/nlogo/tortoise` and `headless/src/main/coffee`. The main files are `Compiler.scala` and `engine.coffee`.

To run tests, run `./sbt` then type `headless/test-only *.tortoise.*`

The tests in `CompilerTests` verify that the compiler produces the expected JavaScript output.

The tests in `TestTortoise` actually run the generated JavaScript using Rhino, run the original code in NetLogo, and verify that the results are the same both ways.

After `./sbt headless/package` you can run `bin/tortoise.sh` to interactively type NetLogo commands into Tortoise.

There's a Jenkins job at http://monk2.ccl.northwestern.edu:8080/job/tortoise/ that automatically runs just the Tortoise tests (not the whole NetLogo test suite) whenever code is checked in on the `tortoise` branch.

### Tortoise in-browser

On the `master` branch in the Teletortoise repo. (Tortoise and Teletortoise share the same server; they are kept separate by having different URLs. Teletortoise is at `/`, Tortoise is at `/local`.)

How to run: install Play 2.1.0, then `play run`, then visit [http://localhost:9000/local](http://localhost:9000/local) in your browser.

## Development status

a short slide deck summarizing our progress on Tortoise (as of February 2013) is here:

 * https://docs.google.com/presentation/d/1uaePkjQbj0SKoP-CIlvsnRCuGl_Oi8UW_IGWMSIxWNE/edit?usp=sharing

a longer report on our progress as of April 2013 is here:

 * [[Tortoise year 1]]

and a probably somewhat out of date summary of progress since then:

 * [[Tortoise year 2]]

### Applet replacement plan

 * agent engine
   * agentsets
   * breeds
   * topologies
   * links
   * lists
   * strings
   * math, trigonometry, statistics
   * distances and angles
   * colors
   * import-world
   * export-world
   * world resizing
   * file I/O
   * miscellaneous primitives
 * finish renderer
  * shapes
  * labels
  * links
  * topologies
  * perspectives
 * view update subsystem
 * compiler
   * refactoring so front end stands alone
   * control structures
   * recursion
   * tasks
 * plotting:
   * engine support
   * front end
 * interface widgets:
   * buttons
   * sliders, switchers, choosers
   * output area
   * mouse handling in view
 * other GUI:
   * speed slider
   * tick counter
   * runtime error handling
 * provide “Save as Tortoise” from desktop app?
  * include info tab
  * include code

#### Out of scope?

 * command center
 * Code tab

#### Farther out of scope

 * logging
 * 3D worlds
 * 3D view
 * System Dynamics Modeler
 * arrays, tables, matrices
 * GIS
 * GoGo
 * movies
 * network extension
 * profiler

### Current work

 * compiler refactoring (Seth)
 * Nashorn support (Seth)
 * HubNet client (Jason)
 * accounts/login? (Jason)
 * front end refactoring (Bryan)
 * experimental in-browser authoring (Bryan)
 * renderer improvements (shapes, links, etc) (Bryan)
 * Models Library and loading third-party models (Bryan)

### Log

 * April 2013: syntax-highlighting editor (Jason)
 * March 2013: experimental embedding in Concord Consortium's Lab environment (Bryan)
 * January 2013: Termites and Life models working in-browser (Seth, Jason, Bryan)
 * January 2013: Termites and Life models working headless on Rhino (Seth)
 * January 2013: work on Tortoise proper begins
 * January 2013: research/testing on Rhino and Nashorn (Seth)
 * late 2012: preparatory compiler refactoring and StructureParser rewrite (Seth)
 * 2012: NetLogo model replications in CoffeeScript (Bryan, Owen)
 * 2012: initial version of Teletortoise up and running (Jason, Philip, Bryan, Seth)
 * 2012: model runs GUI (Nicolas)
 * 2012: model runs rewrite (Seth, Nicolas)
 * 2011–2012: research on alt-JS languages (Seth, Jason)
 * 2011: preliminary work on model runs (Josh Cough, Seth)