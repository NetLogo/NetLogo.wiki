(“beak” refers to the web-based UI shared by [[Tortoise]] and Teletortoise)

in progress (features):

 * get Wolf Sheep Predation, Climate Change, and similar models running:
   * first by working around missing features:
     * prepare versions of the models that need fewer features (Seth, all)
     * add any missing prims needed to make them run (Seth, all)
     * get them running in-browser (all)
   * then add those features back:
     * add tick counter back in (Frank)
     * add breeds back in (Frank)
     * add vertical cylinder and `can-move?` back in
     * anything else to add back in?
     * buttons
     * sliders, switches, plots, monitors?

in progress (infrastructure):

 * evaluate Scala-JS (Jason) (ongoing since August 2013)
 * hook Tortoise up to headless.lang testing infrastructure (Seth, Jason) (ongoing since July 2013)
   * classify tests as expected to pass or not
   * runtime error handling
   * (much else)
 * refactoring compiler front end, cutting dependencies on JVM engine (Seth) (ongoing since late 2012)
 * cleanup/consolidation and stability of “beak” (Bryan) (ongoing since early 2013?)

other ongoing stuff:

* improve or replace existing CoffeeScript engine code (Frank, Jason)
* evaluate TypeScript and/or Dart (Bryan, all)
* further “beak” improvements (Bryan)
* continue evaluating Nashorn (Seth) (some work done; on hold for now)
* ongoing testing of Scala 2.11 (Seth) (sporadic, ongoing)

done:

* September 2013
    * √ randomized execution order (Seth)
    * √ tick counter (Frank)
    * √ restructuring of compiler packages (Seth)
    * √ clean up headless.lang testing infrastructure (Seth)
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