(“beak” refers to the web-based UI shared by [[Tortoise]] and Teletortoise)

in progress (main features):

 * get more models running
  * general primitives and language features
  * links, link breeds, drawing layer, ...
 * improve the browser UI
  * buttons, sliders, plots, ...
 * improve engine performance
 * begin replacing Java applets on CCL site with Tortoise

in progress (infrastructure):

 * throw out 1st-iteration engine, replace with 2nd-iteration engine (Jason)
 * RequireJS support, no more globals (Bryan)
 * further testing infrastructure improvements (Seth, all)
 * refactoring compiler front end, cutting dependencies on JVM engine (Seth) (ongoing since late 2012) (see architecture diagrams in [these slides](https://docs.google.com/presentation/d/1PGFkagXssb9Pyj7MLRgDnF5lyFrFhWqYrKn_FnLWeno/edit?usp=sharing))
 * web hosting? (Jason)

other ongoing stuff:

* drawing layer
 * use drawing actions (from model runs work)
* sliders, switches, plots, monitors?
 * use plotting actions (from model runs work) for plots
* improve or replace existing CoffeeScript engine code (Frank, Jason)
* evaluate TypeScript and/or Dart (Bryan, all)
* further “beak” improvements (Bryan)
* further embeddability (Bryan)
* ongoing testing of Scala 2.11 (Seth) (sporadic, ongoing)

hopefully eventually:
* model runs (recording, rewinding, replaying, sharing)
* in-browser authoring

on hold:

* evaluate Scala-JS (Jason) (since August 2013)

done:

 * March 2014:
   * √ move to Nashorn and Java 8 (Seth)
   * √ command tasks, reporter tasks (Seth)

 * February 2014:
   * √ Automatic widget generation (Frank)
   * √ Ramp Game for Concord (Frank, Bryan)

 * January 2014:
   * √ Climate Change for Concord (Frank, Bryan)
   * √ Engine optimizations (Bryan)
   * √ Benchmarking system (Jason)

 * December 2013:
   * √ Topologies (Frank)
   * √ Mouse support (Bryan)
   * √ Graphing with Lab (Bryan, Frank)

 * November 2013:
   * √ refactored Tortoise compiler produces cleaner JavaScript (Seth)
   * √ basic support for running language tests (Seth)
   * √ basic links support (Frank)
   * √ run CoffeeScript in Node not Rhino for faster turnaround (Seth)
   * √ “Show NetLogo Code” button in standalone pages (Seth)
   * √ “Powered by NetLogo” notice in standalone pages (Seth)
   * √ Tortoise development moved out of NetLogo repo into its own repo (Seth, Jason)
   * √ pilot project for JavaScript generation via ASTs tried, set aside (Seth)
 * October 2013:
   * √ merged two JSON serializers (Bryan)
   * √ many more primitives implemented (Frank, Seth)
   * √ lots more models work now: Ants, Boiling, B-Z Reaction, Climate Change, Fire, Life, Rope, Sandpile, Slime, Termites, Vants, Voting, Wolf Sheep Predation (run them all [here](http://ccl.northwestern.edu/tortoise/2013-10-25/)) (Frank, Seth)
   * √ much faster patch rendering, faster rendering overall (Bryan)
   * √ basic topology support (Frank, Bryan)
   * √ basic breeds support (Frank)
   * √ use WebJars to manage JavaScript dependencies (Bryan)
   * √ compilation via HTTP instead of WebSockets (Bryan)
   * √ turtle shapes read from model file (Bryan)
   * √ integration with Lab framework (Bryan, Stephen)
   * √ Travis for continuous integration (Seth)
   * √ custom UI for Climate Change model (Bryan)
 * September 2013
    * √ randomized execution order (Seth)
    * √ tick counter (Frank)
    * √ restructuring of compiler packages (Seth)
    * √ clean up headless.lang testing infrastructure (Seth)
    * √ speed slider (Bryan)
    * √ beak refactoring and overall stability (Bryan)
 * August 2013
    * √ Frank Duncan hire (all)
    * √ get CI builds going on Travis (Seth)
    * √ move to sbt 0.13 (Seth)
 * July 2013
    * √ merge latest headless branch code onto tortoise branch (Seth)
    * √ make T/TT web app work with latest code on headless branch (Jason, Seth)
 * earlier
    * √ syntax highlighting code editor (Jason)
    * √ edit Code tab in-browser (Bryan)
    * √ all Models Library models available in Teletortoise (Bryan)
    * √ all turtle shapes now supported (Bryan)
    * √ substantial progress on compiler front end refactoring (Seth)
    * √ assorted devel infrastructure stuff (Seth):
        * √ branch Tortoise off headless not master (many fewer distractions there)
        * √ move to Java 7
        * √ drop PicoContainer

for even earlier history, see [[Tortoise year 1]]

## Applet replacement plan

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
  * this would probably need to call out to a web-based compilation service since the version of the NetLogo compiler on the headless and tortoise branches has diverged substantially from the one in the Swing version of NetLogo

### Out of scope?

 * command center
 * Code tab

### Farther out of scope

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