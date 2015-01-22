Consider this page incredibly obsolete.  Its foundation is atop the supposed "needs" for a grant from 2012.  Hardly work—if any at all—was ever done on this, and it's not at all apparent why any work should continue on this project.  Instead, this has since been swept aside for a more general proposal to entirely redesign HubNet to be restrictive in the ideas it allows users to put in place.  Perhaps some of the motivations behind this "teacher client" should be taken into consideration when the HubNet redesign occurs.

This page describes the design of the HubNet Teacher Client (or HubNet Server View) and the tasks required. 

## Development status

As of June 2012, it seems unlikely this work will go forward anymore. On the ABM+ project, in the short run we'll be running HubNet the traditional way, and in the longer run, we're hoping to build student and/or teacher clients that run on HTML5+JavaScript instead of on the JVM. — ST 6/25/12

## Background

First a brief description of the problem: for our [ABMPLUS grant](http://ccl.northwestern.edu/abmplus/), HubNet needs to run headlessly on servers. However, this means the GUI isn't available. Therefore, it is difficult or impossible to do things like press buttons, update the widgets in the activity, etc. 

To solve this, we've decided to have another type of HubNet Client connect to the HubNet server. This client won't be a typical client that gets the client view as specified in the HubNet Client Editor. Instead, this client will get sent the widgets that would normally be seen on the server. For this reason, we call this the Server-View-Client. It can also be called the Teacher Client, since it will be used by teachers in the DRK-12 grant. However, since it's not restricted to teachers, I see no reason to call it that.

There are several different parts of the design that need to be explained. The names below signify who is expected to implement that piece.

The coding work is taking place on the abmplus branch in Git.

## Server Side State Machine (Sergey)

First, the server side state machine must be updated to support different client view types. 

 1. 'View Type' (SERVER-VIEW or CLIENT-VIEW) will now be included in all client logon message.
 2. Server will differentiate clients with new states: StandardClientLoggedOn, and ServerViewClientLoggedOn. 
  * The StandardClientLoggedOn state will behave the same as a logged on client in HubNet in NetLogo 4.1.2. 
  * The ServerViewClientLoggedOn state will process activity (widget) messages differently. See Handle Teacher Client Widgets Messages On Server.

## Server Widgets (Sergey)

Once the state machine is updated to accept server-view client logons, it must send the Server-View-Client the widgets from the model. This holds whether the server is running headlessly, or with the GUI.

''What'' is actually sent is still to be determined. The widgets sent to the current HubNet client are "Dummy" widgets, created in the HubNet Client Editor. The contents of these widgets vary slightly from the standard NetLogo widgets. However, we would like to reuse much of the code from the current HubNet client when writing the ServerViewClient. Some refactoring might be required to support both view types, or map the server widgets into Dummy widgets. This is something that needs to be solved. 

## Server View Client (Sergey)

Figuring out what to send for the widgets determines the amount of work done in coding the actual client. It might be that the server massages the widget data, and the client doesn't have to do much of anything. Or, it might be that all of the work is done on the client.

We hope that the ServerViewClient will behave exactly as the existing client. When a widget is changed by the user, it will send an activity message to the server. However, there will still be some features that will need to be added to the client. This list will likely grow.

 * Forever Buttons - the current HubNet client has no forever buttons. It will need them.
 * Handling widget diff's from the server. (See Handling Widget Diffs on the ServerViewClient)

### ServerView Executable? (Sergey)

NetLogo ships with an executable for the HubNet client. Users will need a way to open a ServerViewClient. This could be as simple as a radio button on the current HubNet client connect screen, or it could be as much as an entirely new executable named 'HubNet Server View Client'. Separating them means that students won't be able to accidentally (or intentionally) click the server view radio button, however involves more overhead from devel. 

For now, we plan to implement the radio button, and will decide on whether or not to split out a new executable later.

## Keeping Track of Widgets (Josh)

The ServerView Client will need to be aware of changes made to widgets (via code, or by humans clicking the GUI). This will likely require keeping track of widgets a little better than we do currently. As an example of this; not all of the widgets even exist in headless (Buttons come immediately to mind).

One potential avenue of keeping track is to separate out widget and widget.gui packages. The widget package could then be moved somewhere that is accessible to headless, HubNet, and other packages.

However, this sounds like a fairly heavy refactoring. It might be necessary to do something more hackish, allowing the HubNet server to get at just enough information, without radically changing any of the existing package structure. There are good arguments to both approaches. 

## Handling ServerViewClient Widgets Messages On Server (Josh)

The ServerViewClient will send activity messages in much the same way that the existing HubNet client sends them now. When a button is clicked, and ActivityMessage is sent to the server. Upon receiving an Activity message from a client, the server would normally put the message into the HubNet queue, allowing it to be consumed by NetLogo code. This cannot happen for the ServerViewClient, whose messages must be handled specially. 

It's not yet entirely clear how we are going to handle these messages differently. This relies heavily on the implementation of the previous section, 'Keeping Track of Widgets'. While a fuller explanation is needed, I'm putting it on hold until digging in a bit. 

## Packaging Widget Diffs To Send to ServerViewClient (Josh and Sergey)

The server must send new widget values to the ServerViewClient if a widgets value is changed. This could happen if some code calls something like "set my-slider 60", or if someone is moving sliders on the actual server GUI. 

The implementation of this feature is also dependent on how we keep track of widgets. 

I (Josh Cough) am making the decision that we could only package up and send widget differences on a display update (via the display or tick commands). This does leave open the possibility that the ServerViewClient becomes out of date with the current state of the server. However, I believe this to be an unlikely scenario. The most likely scenario is that someone is using the ServerViewClient because the server is running headlessly. They will click a forever button that runs some code that might call "set my-slider 60", but very likely calls tick or display. But...ticks might happen so fast as to overwhelm the network with diff messages. This is probably also an unlikely scenario, but might be one we have to consider. These topics should all be brought up at the next devel meeting. 

## Control Center

Ideally, the ServerViewClient would also have access to the HubNet Control Center, with all the functionality in it today. This seems like functionality that wouldn't be too difficult to add on after the the remainder of the work here is done. 

## Command Center

As with the HubNet Control Center, the ServerViewClient should have access to the Command Center. This also seems like functionality that wouldn't be too difficult to add on after the the remainder of the work here is done. 

## State Machine Diagram

While the state machine diagram, [here](https://raw.github.com/NetLogo/NetLogo/ea9ba3615e562c65baaca606bd5dc42dc7747c13/devel/ServerSideConnectionStateMachine.pptx), is informative, it needs to be accompanied by the following text to be fully understood.

### Key

 * Server State - this is pretty clear. The server is waiting for a message from the client and will transition when it comes in.
 * Server Decision - A decision made on the server when it recieves a message. 
 * Server Action - the server is sending a message to the client. Maybe this should be renamed "Server Message", but I think thats equally unclear. Each Server Action description does begin with "Send", and hopefully thats good enough.
 * Client Message - the client has sent this message to the server, and the server is now processing it. 
 * Queue Message - the server is now putting this message into the HubNet Queue to be processed by NetLogo code. 

## Server states

### Handling out of order messages

Notice that the Awaiting Version state handles an "Other" message by sending an Out of Order message to the client. "Other" really means anything other than Version for this case. For each other Server state in the diagram, this transition is implicit. If the state doesn't have a transition for a particular message type, it means that receiving that message type would result in sending Out of Order to the client.

### Handling disconnects

Also implicit in each state is disconnect handling. If a client suddenly disconnects, the server automatically transitions to the disconnected state, and takes no action. 

This means the diagram is probably wrong for Client Logged In. If a client disconnects while in that state, the server must put an Exit Message in the HubNet Queue.

### Start state

Right now, disconnected is the start state, and that's why it has the little triangle next to it. Maybe awaiting version should be the start state, or maybe we could introduce another state called "Start State" that handles a connection. But it doesn't really matter. Using disconnected as the start state here works fine. 

### Process Message Box

This box has a question mark for a couple of reasons. One, because we haven't 100% flushed out how to implement processing server-view client messages. And two, because even if that was done, it would be unclear how to represent that in this diagram :)
