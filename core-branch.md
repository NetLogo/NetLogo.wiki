The `core` branch in Git contains a reduced version of NetLogo from which many features have been removed.

The smaller codebase is easier to build, understand, and modify than the full one. It builds faster and the smaller test suite runs faster.

We hope it will be useful to NetLogo developers:

 * ...as a place for new developers to learn
 * ...as a more pleasant place for anyone to begin work on proposed new features
 * ...as smaller and easier to port to new systems and environments

Kept features include:
 
 * very nearly the whole language
 * editable Interface tab, editable Code tab
 * Command Center
 * syntax highlighting editor
 * headless mode
 * headless BehaviorSpace
 * extensions API and a few extensions

Kept for now, but perhaps not for much longer:

 * Java 5 support
 * continuous updates
 * ask-concurrent
 * bytecode generator

Already removed:

 * most extensions
 * applet
 * 3D view
 * NetLogo 3D
 * HubNet
 * System Dynamics Modeler
 * logging
 * compatibility with model files saved from old NetLogo versions
 * Info tab
 * BehaviorSpace GUI
 * include files GUI
 * movie making
 * printing
 * turtle and link shape editors
 * agent monitors
 * User Manual and quick help
 * agent monitors
 * world resizer controls
 * Zoom menu
 * Mathematica link
 * release bundles and installers
 * extensions built against development jar
  * (instead, they build against a released lite jar)
