The `core` branch in Git contains a reduced version of NetLogo from which many features have been removed.

The smaller codebase is easier to build, understand, and modify than the full one. It builds faster and the smaller test suite runs faster.

We hope it will be useful to NetLogo developers, both as a place for new developers to learn, and as a more pleasant place to begin work on proposed new features.

Kept features (at least for now!) include:
 
 * very nearly the whole language
 * Interface tab, Code tab
 * Command Center
 * syntax highlighting editor
 * headless mode
 * headless BehaviorSpace
 * bytecode generator

Kept for now, but perhaps not for much longer:

 * Java 5 support
 * headless NetLogo 3D
 * continuous updates
 * ask-concurrent

Already removed:

 * most extensions
  * (some remain: `array`, `table`, a few others)
 * applet
 * 3D GUI, 3D view
  * (headless support for 3D models remains)
 * HubNet
 * System Dynamics Modeler
 * logging
 * compatibility with model files saved from old NetLogo versions
  * not all scraps of code for this have been removed, but many have, including `compiler.AutoConverter`
 * Info tab
 * BehaviorSpace GUI
   * (headless remains though)
 * movie making
 * printing
 * turtle and link shape editors
 * agent monitors
 * User Manual and quick help
 * agent monitors
 * world resizer controls
 * Zoom menu
 * release bundles and installers
 * extensions built against development jar
  * (instead, they build against a released lite jar)
