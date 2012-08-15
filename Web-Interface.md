This interface mimics the NetLogo interface, and currently runs in Chrome, Firefox, and Internet Explorer 9.
It is implemented with Javascript, though soon this will be converted to Coffescript.  It makes use of the paper.js drawing library and the HTML5 canvas element.

Currently it is hosted [here](github.com/philipwoods/Web-Sockets).

## Current Features

The webpage currently connects to a node.js express server, which connects to a headless NetLogo instance running on a Play server.

The user can input commands to alter the model and request information about agents' current state, as through the command center.  When the user sends a message, the node server relays the request to the Play server.  The Play server replies with the relevant information, and the node server formats it and relays it to all users currently connected.

The interface also includes a model of the NetLogo view.  Every tick, the Play server will emit a JSON object containing the tick number and any alterations to agents that occurred during the tick.  The webpage uses this to create a complete model of the current state of the world, then hands this model to the paperscript that will render it onto the canvas.  Currently, the node server is set up to mimic this behavior.

## To Do

### High Priority

* Set up the Play server to emit change data each tick
* Convert Javascript into equivalent Coffeescript for reading ease
* Implement buttons, sliders, etc.
* Consolidate the node server functionality into the Play server
    * Move from socket.io to Websockets
* Preserve separate sessions on the server for different users

### Low Priority

* Add more turtle shapes