The current NetLogo architecture for mouse primitives is terrific for simple, straightforward mouse interaction. For more complex interaction, however, it is lacking. As NetLogo toes toward a world where touch interactions become more and more common, the NetLogo API should adjust to allow a rich exploration of that space.

## Current API

The current NetLogo API consists of the following methods:

* `mouse-down?` - returns true if the mouse is currently down
* `mouse-inside?` - returns true if the mouse is inside the current view
* `mouse-xcor` - returns the xcor of the current mouse location
* `mouse-ycor` - returns the ycor of the current mouse location

## Possible API Designs and Considerations

### Level of abstraction - NetLogo Model

The NetLogo mouse primitives are typically used to locate a patch or turtle within the given model. However, the mouse API provides little assistance in getting these items.

### Managing Multiple interaction streams

Similarly, whereas mouse events are typically atomic (each one is unrelated to the one before and after), touch events represent a connected set of events (a "gesture"). It is worth considering whether NetLogo model authors are interested in a stream of touch events or whether that information is best filtered out. Also worth considering is whether touch events should use their stream to differentiate between different streams.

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

Typically, NetLogo models use subsequent calls to `mouse-down?` to determine whether the mouse is down at a given point. Using global variables, it's possible to determine whether the mouse has been pressed, released, or clicked (press + release). Since the mouse and touch paradigms have different expectations, it isn't clear that "pressed" represents a useful concept in the world of touch.

### Multi-Threaded environment considerations

The current mouse API freezes the job thread while it looks for events on the UI thread. This is unacceptable for the touch API. The touch API must not lock the job thread while waiting on the UI thread. A thread-safe data structure should be used to transfer information about touch between the UI thread and the job thread. An event handler will need to be registered on the canvas/view at the time of canvas/view creation which tells JavaFX to listen for touch events and records those events (probably to the thread-safe data structure). As the number of touch events tends to grow quite large, the queue will need to allocate a fixed capacity (and perhaps implement some sort of stale-data removal protocol) to prevent excessive memory usage while maintaining the ability to store and access relevant events.

## Suggested API