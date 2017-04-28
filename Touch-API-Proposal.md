The current NetLogo architecture for mouse primitives is terrific for simple, straightforward mouse interaction. For more complex interaction, however, it is lacking. As NetLogo toes toward a world where touch interactions become more and more common, the NetLogo API should adjust to allow a rich exploration of that space.

## Current API

The current NetLogo API consists of the following methods:

* `mouse-down?` - returns true if the mouse is currently down
* `mouse-inside?` - returns true if the mouse is inside the current view
* `mouse-xcor` - returns the xcor of the current mouse location
* `mouse-ycor` - returns the ycor of the current mouse location

## Possible API Designs and Considerations

### Level of abstraction - NetLogo Model



### Managing Multiple interaction streams

### Managing different types of interaction

The JavaFX UI tooklit enumerates 4 types of touch events:

* Touch Moved
* Touch Pressed
* Touch Released
* Touch Stationary

And 7 different types of mouse events:

* Mouse Moved
* Mouse Entered
* Mouse Exited
* Mouse Pressed
* Mouse Released
* Mouse Clicked
* Mouse Dragged

Typically, NetLogo models use subsequent calls to `mouse-down

### Multi-Threaded environment considerations

