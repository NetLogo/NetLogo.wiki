For less detail, see the [condensed version history](http://ccl.northwestern.edu/netlogo/5.0/docs/versions.html) in the NetLogo User Manual.

For help running models made in old versions, see the [Transition Guide](http://ccl.northwestern.edu/netlogo/5.0/docs/transition.html).

## NetLogo 5.0RC7

January 17, 2012 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=5&state=closed)

 * reduced default stack size to 8 megabytes (was 16 in 5.0RC6). custom stack size now obtainable using e.g. `-Dorg.nlogo.stackSize=2` instead of `-Xss2m`
 * to reduce memory usage, no longer set stack size VM-wide, but only for NetLogo code threads
 * fixed regression where temporary plot pens didn't appear in plot legends
 * fixed regression where recompiling a model that uses temporary plot pens caused an error
 * fixed Windows-only bug where there was no delete button for plot pens
 * fixed plot edit dialog to respond properly to resizing
 * tweaks: issues [#53](https://github.com/NetLogo/NetLogo/issues/53), [#57](https://github.com/NetLogo/NetLogo/issues/57), [#58](https://github.com/NetLogo/NetLogo/issues/58)

## NetLogo 5.0RC6

January 9, 2012 — [milestone](https://github.com/NetLogo/NetLogo/issues?milestone=4&state=closed)

 * fixed bug where NetLogo failed to load models containing plot code beginning with a space ([#48](https://github.com/NetLogo/NetLogo/issues/48))
 * new curricular model: Connected Chemistry Atmosphere ([#49](https://github.com/NetLogo/NetLogo/issues/49))
