Primary goals:

 * Applet replacement

In progress:

 * Primitives: New support, better support, better error messages (Jason)

Hopefully eventually:
  * Widget authoring
  * Model runs (recording, rewinding, replaying, sharing)

Done:

 * August 2015:
   * Opening random model on startup (Bryan)
   * Improving on- and off-site documentation (Jason, Robert)
   * Correcting behavior of `stop` (Robert)
   * New color scheme (Robert, Jason)
   * Drawing layer (using drawing actions from Model Runs) (Jordan, Jason, Bryan, Robert)

 * July 2015:
   * Release scramble of adding infrastructure, making many tweaks, putting out small enhancements, and making bug fixes (Robert, Bryan, Jason)
   * Perpetuating custom shapes across recompiles (Robert)
   * Dogfooding NLW pages embedded in iframes (Bryan)
   * "Export as HTML" (as a fully-in-browser reimplementation of "create standalone") (Bryan)

 * June 2015:
   * Widget display cleanup (Bryan)

 * May 2015:
  * `follow`/`ride`/perspectives support in GUI (Bryan)
  * Drawing link shapes (Jordan, Jason)

 * April 2015:
   * Link serialization (Jason)
   * Drawing event serialization (Robert, Jason)

 * March 2015:
   * ScalaJS compiler (Robert)
   * Web hosting survey (Robert)
   * Editable Info tab (Jordan, Jason)
   * Improved IE support (Bryan)

 * February 2015:
   * Tortoise Command Center (Bryan)

 * January 2015:
   * Finally finished compiler refactoring/disentangling front-end of compiler from the rest (Robert, Seth, Jason)

 * December 2014:
   * Improved link support and performance (Jason)

 * November 2014:
   * Galapagos model status API (Robert)
   * Galapagos serialization, compiler API, and widget databinding (Bryan)

 * October 2014:
   * Plotting (Jason)
   * Mouse support (Jason, Bryan)
   * Infrastructure for running tests in the browser (Robert)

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

 * [ ] agent engine
   * [x] agentsets
   * [x] breeds
   * [x] topologies
   * [x] links
   * [x] lists
   * [x] strings
   * [x] math, trigonometry, statistics
   * [x] distances and angles
   * [x] colors
   * [ ] import-world
   * [ ] export-world
   * [ ] world resizing
   * [ ] file I/O
   * [ ] miscellaneous primitives
 * [x] finish renderer
  * [x] shapes
  * [x] labels
  * [x] links
  * [x] topologies
  * [x] perspectives
 * [x] view update subsystem
 * [ ] compiler
   * [x] refactoring so front end stands alone
   * [ ] control structures
   * [x] recursion
   * [x] tasks
 * [x] plotting:
   * [x] engine support
   * [x] front end
 * [x] interface widgets:
   * [x] buttons
   * [x] sliders, switchers, choosers
   * [x] output area
   * [x] mouse handling in view
 * [ ] other GUI:
   * [x] speed slider
   * [x] tick counter
   * [ ] runtime error handling
 * [x] provide ability to convert `.nlogo` files to Tortoise
  * [x] include info tab
  * [x] include code
  * [x] this would probably need to call out to a web-based compilation service since the version of the NetLogo compiler on the headless and tortoise branches has diverged substantially from the one in the Swing version of NetLogo
 * [x] Command Center
 * [x] Code tab

### Farther out of scope

 * logging
 * 3D worlds
 * 3D view
 * System Dynamics Modeler
 * Extensions: arrays, tables, matrices, GIS, GoGo, network extension, profiler
 * movies