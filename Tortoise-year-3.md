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
 * refactor nlogo file parsing code (Frank)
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

for even earlier history, see [[Tortoise year 2]] and [[Tortoise year 1]]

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