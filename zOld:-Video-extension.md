(This page dates back to mid-2012 and pertains to an extension that never really saw a proper release, eventually becoming abandoned.  RIP, GST-Video Extension.  RIP, this wiki page.)

This extension is designed to get video from a camera or local media files (e.g. **wmv**, **mp4**, etc.), perform processing on it, and finally deliver it to NetLogo to be used in models.  This extension makes use of the Open Source framework [GStreamer](http://gstreamer.freedesktop.org).

## Current Features
* Grab individual frames from a webcam
* Play a variety of video files and grab individual frames from them
  * Pause/Play video
  * Seek to specific times in the video
  * Loop video
* Record webcam input to **.ogg** or **.mkv** files (experimental)
* Perform the following video processing tasks:
  * Contrast adjustment
  * Hue adjustment
  * Brightness adjustment
  * Saturation adjustment
  * Edge detection

##To Do
#High Priority (necessary for solid base functionality)
* Test cross-platform (Windows/Linux/*ix) functionality (extension was built/tested on OS X.)  Main thing to look at is webcam plugin which varies between platforms.
* Video processing takes relatively high CPU usage.  More testing needs to be done to determine possible causes of this and which format(s) suffer the worst.
* Determine a final plugin manifest to be distributed with extension.  That is, determine which GStreamer plugins are needed to play supported media and capture from cameras on supported platforms.  OpenCV library may be required for OpenCV plugins to work.
* Look into open issues on GitHub repository.

#Low(er) Priority
* Recording only works with **.ogg** and **.mk4** file formats.  It _should_ theoretically work with others but is not.  Code for recording is from [Andres Colubri's](http://codeanticode.wordpress.com) **GSVideo** and he may have some insight on getting it working.
* Add more computer-vision functionality (blob-detection, face/feature-detection, etc.)  Development of these will likely benefit from a dedicated computer-vision library, such as OpenCV.
* Fix aspect ratio so it can dynamically be applied while video is playing (right now, aspect ratio must be applied at pipeline creation.)