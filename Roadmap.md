This page is a guide to the future plans for future NetLogo releases.

## JVM NetLogo

JVM NetLogo has several distinct development paths, primarily for historical reasons. Each of these development paths will be covered separately below. Please see also [[Branches]] for more information.

### 5.3

The 5.3 series in NetLogo will be about providing updates to existing users without breaking backward compatibility with extensions. Work for this will be tracked under the 5.x branch on github. Potential features for 5.3.1 include the following:

* Models library updates
* Updates to NetLogo Web export
* Critical bugfixes
* re-bundle Mathematica link (still under consideration)

### Hexy

Hexy is an upcoming NetLogo major version with the goal of easing NetLogo maintenance and development. The major release is intended to lay the groundwork for a series of smaller releases which will add a number of features. Planned changes include:

* A new and improved NetLogo file format
* A shared NetLogo compiler library used by both NetLogo and NetLogo Web
* Update downloader integrated into NetLogo
* An extensions API for adding elements to the NetLogo UI

### "6.0/6.x"

6.x was the tentative release number for a related cluster of features aimed at modularizing NetLogo. This work is not actively ongoing, although changes from this work will likely be incorporated into Hexy. This work included:

* Modelruns (replayable model features)
* Code completion
* Upgraded JOGL
* A "Plugin" system which would allow substantial NetLogo modifications from jars loaded at runtime

