## Status

(this page and project are obsolete as they have been subsumed into [Teletortoise](https://github.com/NetLogo/Teletortoise))

## Description

This interface mimics the NetLogo interface, and currently runs in Chrome, Firefox, and Internet Explorer 9.
It is implemented with Javascript, though soon this will be converted to Coffescript.  It makes use of the paper.js drawing library and the HTML5 canvas element.

Currently it is hosted [here](https://github.com/philipwoods/Web-Sockets).

## Current Features

The webpage currently connects to a node.js express server, which connects to a headless NetLogo instance running on a Play server.

The user can input commands to alter the model and request information about agents' current state, as through the standard NetLogo command center.  When the user sends a message, the Node server relays the request to the Play server.  The Play server replies with the relevant information, and the Node server formats it and relays it to all users currently connected–essentially creating a NetLogo instance that is interacted with through a chatroom.

The interface also includes an implementation of the NetLogo view.  Every tick, the Play server will emit a JSON object containing the tick number and any alterations to agents that occurred during the tick.  The webpage renders this information through Paper.js to keep the users' interface visually up-to-date regarding the state of the model.  Currently, the Node server is set up as an additional proxy between the client and the Play server, but will eventually be done away with.

## To Do

### High Priority

* Set up the Play server to emit change data each tick
* Consolidate the Node server functionality into the Play server
    * Move from socket.io to Web Sockets
* Implement a multi-user, multi-NetLogo-instance system

### Low Priority

* Implement buttons, sliders, etc.
* Convert Javascript into equivalent Coffeescript for reading ease
* Add more turtle shapes