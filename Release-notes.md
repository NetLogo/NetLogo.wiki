For less detail, see the [condensed version history](http://ccl.northwestern.edu/netlogo/5.0/docs/versions.html) in the NetLogo User Manual.

For help running models made in old versions, see the [Transition Guide](http://ccl.northwestern.edu/netlogo/5.0/docs/transition.html).

## NetLogo 5.0RC7

January 17, 2012 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=5&state=closed)

 * to reduce memory usage, no longer set stack size VM-wide, but only for NetLogo code threads; reduced default stack size to 8 megabytes (was 16 in 5.0RC6); custom stack size now obtainable using e.g. `-Dorg.nlogo.stackSize=2` instead of `-Xss2m` ([#55](https://github.com/NetLogo/NetLogo/issues/55))
 * fixed regression where temporary plot pens didn't appear in plot legends ([#56](https://github.com/NetLogo/NetLogo/issues/56))
 * fixed regression where recompiling a model that uses temporary plot pens caused an error ([#54](https://github.com/NetLogo/NetLogo/issues/54))
 * fixed Windows-only bug where there was no delete button for plot pens ([#59](https://github.com/NetLogo/NetLogo/issues/59))
 * fixed plot edit dialog to respond properly to resizing ([#61](https://github.com/NetLogo/NetLogo/issues/61))
 * tweaks: [#53](https://github.com/NetLogo/NetLogo/issues/53), [#57](https://github.com/NetLogo/NetLogo/issues/57), [#58](https://github.com/NetLogo/NetLogo/issues/58)

## NetLogo 5.0RC6

January 9, 2012 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=4&state=closed)

 * fixed bug where NetLogo failed to load models containing plot code beginning with a space ([#48](https://github.com/NetLogo/NetLogo/issues/48))
 * new curricular model: Connected Chemistry Atmosphere ([#49](https://github.com/NetLogo/NetLogo/issues/49))

## NetLogo 5.0RC5

January 2, 2012 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=3&state=closed)

 * new models: Sandpile, Bug Hunt Predators and Invasive Species ([#34](https://github.com/NetLogo/NetLogo/issues/34))
 * add Chinese localization contributed by Yu Yanfei ([#37](https://github.com/NetLogo/NetLogo/issues/37))
 * fixed broken Russian localization ([#31](https://github.com/NetLogo/NetLogo/issues/31))
 * fixed bug where some SDM models behaved incorrectly run headless ([#35](https://github.com/NetLogo/NetLogo/issues/35))
 * fixed 5.0-only regression: GoGo extension didn't work on 64 bit Macs ([#32](https://github.com/NetLogo/NetLogo/issues/32))
 * fixed 5.0-only regression: GIS extension wasn't working in applets ([#33](https://github.com/NetLogo/NetLogo/issues/33))
 * fixed 5.0-only regression: `stop` inside `foreach` didn't work properly in some cases ([#38](https://github.com/NetLogo/NetLogo/issues/38))
 * fixed 5.0-only regression: 3D turtle trails were rendered incorrectly ([#41](https://github.com/NetLogo/NetLogo/issues/41))
 * bundle Java 6 Update 30 for Windows users ([#42](https://github.com/NetLogo/NetLogo/issues/42))

## NetLogo 5.0RC4

November 5, 2011 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=1&state=closed)

 * reporters may now be entered in the Command Center; the `show` command is supplied for you ([#14](https://github.com/NetLogo/NetLogo/issues/14))
 * the Spanish and Russian localizations now appear by default if your operating system is set to that language ([#1](https://github.com/NetLogo/NetLogo/issues/1))
 * fixed regression where models weren't double-clickable on Windows ([#3](https://github.com/NetLogo/NetLogo/issues/3))
 * fixed GIS extension bug ([#8](https://github.com/NetLogo/NetLogo/issues/8))
 * fixed 5.0-only regression in file reading in applets ([#30](https://github.com/NetLogo/NetLogo/issues/30))
 * upgraded Pegdown library powering info tab ([#7](https://github.com/NetLogo/NetLogo/issues/7))

## NetLogo 5.0RC3

October 26, 2011

 * NetLogo is now open source software:
  * source code is online at https://github.com/NetLogo/NetLogo
  * NetLogo license is the GPL (GNU General Public License), version 2 or later
  * User Manual license is Creative Commons Attribution-ShareAlike (CC BY-SA)
  * code examples and most extension are in the public domain (CC0)
 * new models license: Sample Models and Curricular Models license is now Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA)
 * new sample model: Preferential Attachment 3D
 * new curricular models: Bug Hunt Consumers, epiDEM Basic, epiDEM Travel and Control Measures
 * added preliminary Russian localization
 * bundle Java 6 Update 29 for Windows users

## NetLogo 5.0RC2

October 5, 2011

 * app now always adds .nlogo (or .nlogo3d) extension when saving
 * some models with input boxes wouldn't reload after save
 * `run` was evaluating string input twice

## NetLogo 5.0RC1

September 22, 2011

 * improvements:
  * extensions API now supports tasks
  * experimental network extension replaces experimental network prims for distance calculations on networks
 * new fixes:
  * increased NetLogo's default stack size to permit deeper recursion
  * exporting a world that includes tasks now warns you they won't be re-importable
  * combinations of `one-of` and `with` now exit early, as soon as an example is found
  * fixed target frame rate issue where a low target rate slowed the whole UI down
  * fixed intermittent issue where errors in the Code tab could cause an error when switching to the Interface tab
  * improved speed of tasks somewhat
 * fixed regressions:
  * applets weren't working
  * the app didn't work on older Mac OS X versions
  * `report` inside `foreach` didn't work right
  * Interact mode in the 3D view wasn't working
  * HubNet.jar was excessively large
  * some HubNet control center messages were incorrect
  * sliders weren't zooming properly
  * button action keys wouldn't stay enabled
  * typing brackets in code caused noticeable pauses
  * the world wrapping checkboxes in NetLogo 3D weren't disabled
  * 3D rendering was slower

## NetLogo 5.0beta4

August 1, 2011

 * new HubNet prims: `hubnet-clients-list`, `hubnet-kick-client`, `hubnet-kick-all-clients`
 * API docs are included again
 * misc. fixes to Unicode support
 * fixed longstanding bug where 3D objects became brighter the smaller they got
 * misc. HubNet fixes

## NetLogo 5.0beta3

May 27, 2011

 * features:
  * alpha/transparency is now supported in the 3D view and in NetLogo 3D (if you use RGBA colors)
  * some compiler and runtime error messages are now internationalized
 * tweaks:
  * enabled Pack200 support in the applet for faster loading
 * fixes:
  * fixed logging regression in 4.1.3 where changes to the Code tab weren't logged
  * fixed 5.0-only regression where the '<' character would disappear from info tabs
  * fixed 5.0-only regression where the tick counter wasn't visible in new models
  * fixed 5.0-only regression where the Shift Left and Shift Right menu items did the opposite
  * fixed 5.0-only matrix extension regression where `matrix:regress` wasn't working

## NetLogo 5.0beta2

April 21, 2011

 * features:
  * importing worlds is a lot faster now
  * Programming Guide now has preliminary documentation on tasks
 * tweaks:
  * renamed Run tab back to Interface
  * plotting code inside plots is now wrapped in `with-local-randomness`
  * frame rates may now be floating point, and non-positive values are rejected
  * enabled GitHub-flavored blank line handling in Info tab
 * fixes:
  * fixed regression where autoconversion wasn't happening properly for 3D models
  * fixed bug where placement of crosshairs in Settings dialog was incorrect
  * fixed bug where multiple plot pens couldn't be without names
  * fixed bug "Open in Transition Guide" button opened wrong version
  * fixed regression where NetLogo wouldn't open on Java 5 (e.g. on Mac OS X 10.4)
  * fixed regression where HubNet clients couldn't use the mouse in the view
  * fixed intermittent plotting bug
  * fixed plot-related error when running BehaviorSpace experiment
  * fixed problem with UTF-8 characters in the applet

## NetLogo 5.0beta1

March 18, 2011

 * features:
  * Info tabs can now include images and rich formatting, using the "Markdown" markup language
  * Unicode is supported throughout the application
  * GUI is internationalized (but not localized yet except for U.S. English and a preliminary Spanish localization))
  * plotting code can now be removed from the Code tab and put inside each plot instead
  * the default speed of models is now authorable (via a target frame rate setting)
  * buttons can now optionally disable until the tick counter starts (e.g., to disable "go" until "setup" is pressed)
 * language changes:
  * you must now use `reset-ticks` to start the tick counter before using `tick` or `tick-advance`; in existing models, `clear-all` is autoconverted to `__clear-all-and-reset-ticks`; the `reset-ticks` part should be moved to the end of your setup procedure
  * plotting code in plots is normally triggered by `reset-ticks` and `tick`, but may also be triggered by new primitives
`setup-plots` and `update-plots`
  * "tasks" let you store code to be run later
   * also known as first-class functions, closures, and lambdas
   * two new types: command tasks and reporter tasks
   * new primitives: `task`, `is-command-task?`, `is-reporter-task?`
   * these existing primitives now accept tasks: `run`, `runresult`, `foreach`, `map`, `reduce`, `filter`, `n-values`, `sort-by`
  * improved overall list performance. `lput`, `last`, `butlast`, `item`, `replace-item` now take near-constant time instead of linear time. internally lists are now hash tries instead of singly linked lists
  * new primitive `sort-on` lets you say e.g. `sort-on [size] turtles`
  * new primitive `error` lets you cause a runtime error
  * `random-normal` now rejects negative standard deviations
 * HubNet:
  * activities can now be run headless
  * `hubnet-set-client-interface` is no longer required
  * theoretical support for multiple simultaneous client types (undocumented)
  * removed obsolete hubnet-broadcast-view primitive
 * other fixes and changes:
  * tabs renamed to Run/Info/Code (formerly Interface/Information/Procedures); this change is experimental and may not survive till the final release; w are interested in your feedback on this renaming.
  * NetLogo 3D now uses a `.nlogo3d` file extension instead of `.nlogo`
  * the `startup` procedure no longer runs automatically when running headless, or in background BehaviorSpace runs
  * BehaviorSpace now uses an official Scala release (2.8.1) rather than a nightly build
  * on Mac OS X, the app now runs in 64 bit mode by default (on 64 bit machines)
  * upgraded installer for Windows users that we hope will fix some installation issues

## Older versions

See the [condensed version history](http://ccl.northwestern.edu/netlogo/5.0/docs/versions.html) in the NetLogo User Manual.

You can also search the [NetLogo Users Group](http://groups.yahoo.com/group/netlogo-users/) for old release announcements.

