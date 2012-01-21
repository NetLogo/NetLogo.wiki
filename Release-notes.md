For less detail, see the [condensed version history](http://ccl.northwestern.edu/netlogo/5.0/docs/versions.html) in the NetLogo User Manual.

For help running models made in old versions, see the [Transition Guide](http://ccl.northwestern.edu/netlogo/5.0/docs/transition.html).

## NetLogo 5.0RC7

January 17, 2012 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=5&state=closed)

 * to reduce memory usage, no longer set stack size VM-wide, but only for NetLogo code threads; reduced default stack size to 8 megabytes (was 16 in 5.0RC6); custom stack size now obtainable using e.g. `-Dorg.nlogo.stackSize=2` instead of `-Xss2m` ([#55](https://github.com/NetLogo/NetLogo/issues/55))
 * fixed regression where temporary plot pens didn't appear in plot legends ([#56](https://github.com/NetLogo/NetLogo/issues/56))
 * fixed regression where recompiling a model that uses temporary plot pens caused an error ([#54](https://github.com/NetLogo/NetLogo/issues/54))
 * fixed Windows-only bug where there was no delete button for plot pens ([#59](https://github.com/NetLogo/NetLogo/issues/59))
 * fixed plot edit dialog to respond properly to resizing ([#61](https://github.com/NetLogo/NetLogo/issues/61))
 * tweaks: issues [#53](https://github.com/NetLogo/NetLogo/issues/53), [#57](https://github.com/NetLogo/NetLogo/issues/57), [#58](https://github.com/NetLogo/NetLogo/issues/58)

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
 * fixed 5.0-only regression: "stop" inside "foreach" didn't work properly in some cases ([#38](https://github.com/NetLogo/NetLogo/issues/38))
 * fixed 5.0-only regression: 3D turtle trails were rendered incorrectly ([#41](https://github.com/NetLogo/NetLogo/issues/41))
 * bundle Java 6 Update 30 for Windows users ([#42](https://github.com/NetLogo/NetLogo/issues/42))

## NetLogo 5.0RC4

November 5, 2011 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=1&state=closed)

 * reporters may now be entered in the Command Center; the "show" command is supplied for you ([#14](https://github.com/NetLogo/NetLogo/issues/14))
 * the Spanish and Russian localizations now appear by default if your operating system is set to that language ([#1](https://github.com/NetLogo/NetLogo/issues/1))
 * fixed regression where models weren't double-clickable on Windows ([#3](https://github.com/NetLogo/NetLogo/issues/3))
 * fixed GIS extension bug ([#8](https://github.com/NetLogo/NetLogo/issues/8))
 * fixed 5.0-only regression in file reading in applets ([#30](https://github.com/NetLogo/NetLogo/issues/30))
 * upgraded Pegdown library powering info tab ([#7](https://github.com/NetLogo/NetLogo/issues/7))
