## A Note from Jason

This page is totally obsolete.  The pursuit of this predates me, but very, very little was ever done with this idea, and anyone's steps forward on bitmap shapes should be critically thought out.  NetLogo's vector-based shapes allow the shapes to look just as good on any device, regards of screen size or resolution.  Bitmap shapes would not have that luxury, and could consequently cause usability problems.  If ever someone decides that they really want bitmap shapes, I would advise first asking if it wouldn't be better to just make it easier for users to create/import vector shapes instead.

## Notes on the Actual Issue

I'm working on making bitmaps shapes possible for turtles.

Final Goals:

-Users are able to select their own image files to be turtle shapes

-These images can be selected through a window either in the Turtle Shapes Editor or in a similar window

-Image files are saved along with the project

-It would be nice to implement a way to reflect the Color variable


Design Challenges:
-Not sure what to do with the Color property of turtles

-Especially with a long/narrow image, what should be the standard for a turtle with size=1


Immediate to dos:
-Collect information from users wanting bitmap shapes on user requirements


Completed:

-Fixed a bug which didn't allow images to be drawn immediately

-An image "!<filename>" saved in the NetLogo directory can be drawn if Turtle shape is set to <filename>

-Turtle rotates and scales correctly

-When size = 1, the image is scaled so that its longest dimension is equal to that of 1 patch