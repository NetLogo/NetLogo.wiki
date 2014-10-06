Primary goals:

 * Applet replacement

In progress:

 * Galapagos web API improvements (Bryan)
 * Plotting (Jason)

 * Refactoring compiler front end, cutting dependencies on JVM engine (Seth, Jason, and Robert) (ongoing since late 2012) (see architecture diagrams in [these slides](https://docs.google.com/presentation/d/1PGFkagXssb9Pyj7MLRgDnF5lyFrFhWqYrKn_FnLWeno/edit?usp=sharing))

Other ongoing:

* Drawing layer (using drawing actions from Model Runs) (Bryan)
* Web hosting?

Hopefully eventually:
* Model runs (recording, rewinding, replaying, sharing)
* In-browser authoring

Done:

 * September 2014:
    * ClojureScript engine spike (Jordan)
    * Link breeds (Jason)
    * Info tab (Jason)

 * August 2014:
    * Engine overhaul (Jason)
    * Tie modes (Jason)
    * Compiler interface improvements (Bryan)

 * July 2014:
   * Automatic widget generation (Frank, Bryan)
   * Chooser widgets (Bryan)

 * May 2014:
   * Making it easy for Dave's Blockly stuff to hook into Tortoise (Frank)

 * April 2014:
   * Refactor nlogo file parsing code (Frank)
   * Benchmarking and engine infrastructure (Jason)

 * March 2014:
   * Move to Nashorn and Java 8 (Seth)
   * Command tasks, reporter tasks (Seth)

For even earlier history, see [[Tortoise year 2]] and [[Tortoise year 1]]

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