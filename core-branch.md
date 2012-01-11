The `core` branch in Git contains a reduced version of NetLogo from which many features have been removed.

The smaller codebase is easier to build, understand, and modify than the full one. It builds faster and the smaller test suite runs faster.

We hope it will be useful to NetLogo developers, both as a place to learn, and as a more airy and pleasant place to begin work on proposed new features.

The removed features include:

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
