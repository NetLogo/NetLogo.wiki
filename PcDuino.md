The PcDuino project is part of a grant to bring NetLogo to single board computers, targeting first the PcDuino from linksprite (see http://www.pcduino.com).  The work will be done off the 6.x line of NetLogo using java7.

# Timeline

## Milestone 1 - Creation of NetLogo version targeting pcduino (Targeting November 15, 2014)
* 6.x on java7
  * jogl for all platforms including arm (pcduino)
* gpio extension
  * make it work for 6.x line
  * support pwm
* 6.x running smoothly on pcduino v3
  * different rendering pipeline (potentially using opengl for 2d work)
  * boot into netlogo instead of gnome
  * zooming causes huge slowdown (either direction of zoom)
* 6.x running smoothly on pcduino v2 (may be different because less powerful)
  * only included because there may be issues with the less powerful computer
* 6.x benchmarked on raspberry pi
* 6.x backporting features lost in modelruns development (a la [[NetLogo-6.0]])
  * except webstart/applets
  * hubnet client testing! (included as its own item because may be substantial)
  * current extensions to be source compatible (not necessarily binary compatible) with 6.x
  * lots of testing
* Test model runs and custom logging extension on pcduino!
* Release 6.0-RC1! (non grant needed)

## Milestone 2 - Models and course development
* Models library models for pcduino kit

## Milestone 3 - Development of neat new features based on course development (Targeting May 15th, 2015)
* Bug fixes found in 6.0 Release Candidates
* Release 6.0 (non grant needed)
* Hubnet client extension on pcduino?!

## Milestone 4 - Put in classrooms!  Prepare for distribution.
* Work with linksprite to make a kit
