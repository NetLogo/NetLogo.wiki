These features are not officially supported. They may not continue to exist or work in future versions of NetLogo. If any of these are important to your work, stay in touch with the devel team about their status.

== For modelers ==

Don't use secret primitives in models that are intended to be released the public, unless you've arranged in advance with the devel team for the primitives to no longer be secret.

=== Misc ===

 * You can quickly open any model in the Models Library by typing a name, or a part of its name, into the Command Center, preceded by three underscores.  For example, to open Flocking, you might type `___flock`

 * `__reload` will reload the current model from disk

 * `__pwd` will print the working directory

 * `__in-rectangle` is like `in-radius`, but for a rectangle instead of a circle

 * `__parallel-update` lets you compute and set new values for a variable for every agent in an agentset, all at once.  "all at once" means that all the new values are computed before any of the values are changed.  so for example to move all the patch colors up one, you could say `__parallel-update patches pcolor [pcolor-of patch-at 0 -1]` (note: at the moment it only works for patches, not turtles, but we could fix that)

 * `__check-syntax <string>` reports a string result indicating whether <string> was successfully parsed as a NetLogo statement. Either the result is the empty string "", indicating that string will not result in a compiler error if immediately passed to run, or it is an error message indicating the compile error that occurred.

 * `__set-line-thickness` sets the thickness of lines in the shape ( if any are contained in the turtles current shape). it takes a double measured in patches. So 1.0 means one patch wide, zero will always be 1 pixel wide regardless of patch size.

 * `__change-topology` sets the wrapping in x and y directions

 * `__export-drawing` exports only the drawing layer to an image file

 * `<agentset> __max-n-of-with-ties <number number-block>` return n agents with the max value of number-block if the bottom position has a tie return all with the nth place value

 * `<agentset> __min-n-of-with-ties <number number-block>` return n agents with the min value of number-block if the bottom position has a tie return all with the nth place value

 * `__mouse-patch` - returns the patch that the current mouse coords correspond to

=== Links and networks ===

 * `__create-network-preferential <nodes link-breed num-edges>` runs the preferential attachment algorithm on a set of nodes. Makes num-edges links of type link-breed.

 * `__layout-quick` - runs layout-spring with default arguments turtles links and constants relative to the world size.

 * `__average-path-length <nodes linkset>` - returns the average path length for the given set of nodes and links

 * ` nodes __in-network-radius <distance linkset>` - returns the NODES within DISTANCE links.

 * `__network-distance <node linkset>` - returns the number of links between the calling turtle and the specified turtle.

 * `__network-shortest-path-links <node linkset>` returns the list of links in the shortest path between TURTLE and the calling turtle

 * `__network-shortest-path-nodes <turtle linkset>` returns the list of nodes in the shortest path between TURTLE and the calling turtle

=== Narrowcast plotting ===

HubNet can control plots specific to each client:

 * `__hubnet-make-plot-narrowcast <plotname>` designates a plot as narrowcast. 

Both the model and the client should have a plot names plotname.
The plot can then be controlled 
by the following narrowcast plotting primitives.

 * `__hubnet-clear-plot <client-id>`
 * `__hubnet-plot <client-id> <number>`
 * `__hubnet-plot-pen-down <client-id>`
 * `__hubnet-plot-pen-up <client-id>`
 * `__hubnet-plot-point <client-id> <number> <number>`
 * `__hubnet-plotxy <client-id> <number> <number>`
 * `__hubnet-ppd <client-id>`
 * `__hubnet-ppu <client-id>`
 * `__hubnet-set-histogram-num-bars <client-id> <number>`
 * `__hubnet-set-plot-pen-interval <client-id> <number>`
 * `__hubnet-set-plot-pen-mode <client-id> <number>`

=== Preview images ===

Every model in the models library needs a PNG preview image. This image is used in the Models Library window. The preview image should have the same name, and live in the same directory, as the model, but extension .png instead of .nlogo.

NetLogo can automatically generate preview images for models.  In the GUI, `__make-preview` makes a new preview image for the currently loaded model. From the command line, `make previews` redoes the whole models library and `make preview` can be used to remake a single preview.

By default, NetLogo generates a preview image by executing `random-seed 0 setup repeat 75 [ go ]`, and then exporting the contents of the 2D view. You can specify custom preview commands for a particular model by hand-editing the model file and putting your custom preview commands in the section near the end right after the NetLogo version.  (Even if you specify custom commands, NetLogo still does `random-seed 0` before running them, so you don't need to set the random seed yourself unless you don't like 0.)

For example, you'll notice the custom preview commands in the Wolf Sheep Predation model.
{{{
...
false
0
Polygon -7500403 true true 270 75 225 30 30 225 75 270
Polygon -7500403 true true 30 75 75 30 270 225 225 270

@#$#@#$#@
NetLogo 3.0beta2
@#$#@#$#@
setup
set grass? true
repeat 75 [ go ]
@#$#@#$#@
@#$#@#$#@
@#$#@#$#@
}}}

If a model needs a hand-generated preview (for example, a model that requires user interaction), set the custom preview commands to a single pseudo-command, `need-to-manually-make-preview-for-this-model`. Then NetLogo will ignore that model when generating previews.

Note that custom preview commands are also used to generate model checksums.

=== Applets ===

 * Control-clicking (Mac) or right-clicking (other OS) the white background of saved applet will tell you what version of NetLogo the applet was created in, what OS and VM you're running under, etc

== Devel team only ==

The features that follow are probably only of interest to Java/Scala developers.

=== Applets/embedding ===

You can test org.nlogo.window.AppletPanel (used in applets and embedding) by double clicking NetLogoLite.jar or running `make golite`; you'll get a file chooser dialog to pick a model; of course this doesn't catch all bugs that might occur when actually embedded in an applet or application, but it's helpful for some kinds of testing.

If you pass a model path (relative or absolute) on the command line, that model will be opened. example: `make golite ARGS="models/Sample\ Models/Earth\ Science/Fire.nlogo"`

=== Secret primitives  ===
 
 * You can quickly convert a Models Library model into a "normal" model (allowing you to save over it) by using the `__edit` command. This is a bit dangerous, but it's very nice since it allows you to load a model using triple-underscore and then quickly save it.  Note that the title bar does not reflect the change until you save the model. Note that the command will complain if it doesn't find a `.svn` directory in the same place as the model, since if you're not doing this from a Subversion checkout, you're probably making a mistake.

 * `__git` lets you commit a model to Git or run another Git command on the currently open model.  Note it does not save the model for you; normally, you'll need to use `__edit` first, then File->Save, then `__git "commit"`.

 * `__stdout` and `__stderr` let you send output to the standard output or standard error streams.

 * `__dump` reports a string representation of the compiled form of your program; this is helpful for debugging the compiler.

 * `__dump1` reports a string representation of the current procedure only, so you can get a dump of stuff other than the procedures tab

 * `__done` kills the current context; this is used internally in a few places, but might be useful during debugging as well

 * `__boom` is a reporter that does "throw new EngineException", which can be useful during testing and debugging

 * `__ignore` is a command that takes a single input and does nothing with it.  May be useful when writing tests

 * `__frames` is a reporter that tells you how many times the graphics window is been painted since startup or the last time you called `reset-timer` -- handy for measuring graphics performance

 * `__dump-extensions` prints information about loaded extensions; `__dump-extension-prims` prints information about loaded extension primitives

 * `__reload-extensions` forces NetLogo to reload all extensions the next time you compile your model.

 * `__random-state` reports a very long string encapsulating the state of the random number generator.  it's the same string that export-world writes at the top of export files.

=== Command line flags ===

You can pass these to NetLogo in any of the following ways:
  make go ARGS="arg1 arg2 ..."
  java -jar NetLogo.jar arg1 arg2 ...

or by editing dist/NetLogo.install4j (Windows) or dist/NetLogo.app/Contents/Info.plist (Mac OS X) or netlogo.sh (Linux/other)

 * `--events` turns on event tracing, so you can see what components raise events and what components handle them; note that some very commmon events, e.g. PeriodicUpdateEvent, are omitted from the trace

 * `--open MODELNAME` opens the given model in "library" mode which forces Save-As if you try to save (you may use an absolute or relative path)

 * `--launch MODELNAME` opens the given model in normal mode so you can save your changes in place (you may use an absolute or relative path)

 * `--magic MODELSTRING` opens a model matching the given string (just like triple underscore)

 * `--version` prints the NetLogo version number and exits; this is used during the installer-building process

 * `--shortversion` prints the NetLogo version number, not including the revision (e.g. "Rev B"), and exits; this is used during the installer-building process

=== Benchmarking ===

The recommended way to get accurate benchmark results is to run the benchmarks in headless mode from the command line. (The benchmark numbers with graphics on are rarely useful, and having the GUI open will tend to throw off the results even if you freeze the view.)

To run benchmarks, you'll need to have the version you want to benchmark checked out from Subversion. You can benchmark the current trunk, or check out a previous version with a command like:
{{{
svn co svn+ssh://monk.ccl.northwestern.edu/srv/svnrepos/netlogo/tags/4.1pre8 netlogo.41pre8
}}}
Then run the benchmark suite with:
{{{
make bench
}}}
You can benchmark just one of the benchmark models with e.g.:
{{{
make bench ARGS="Ants"
}}}
If you want to specify a time-spent-per-model window of different than the default of min 30 seconds, max 300 seconds (5 minutes), you can do so:
{{{
make bench ARGS="10 30"
make bench ARGS="Ants 10 30"
}}}
The benchmarks will stop before the time limit if the results so far are statistically computed to be 98% likely to be within 0.5% of the "true" answer, so even with the 5 minute default, with any luck it'll move on to the next model in less than the full 5 minutes.

The minimum number is also used as a warmup time, so the 30 second default minimum means each model will take at least 60 seconds: 30 to warm up, 30 to gather data.

If you want reliable data I don't recommend using a warmup time of less than 30 seconds. If all you need is rough ballpark figures, "5 5" works OK.

A little progress report is printed every 10 seconds, so you have something to look at, and so you can stop the benchmark if you notice something going wrong. For example, if all of a sudden there is a big jump in the standard deviation, then your computer probably decided to perform some unrelated task in the middle of the benchmark, and now the results are screwed up. (This will result in the statistics code thinking a very large number of runs is needed, which means you'll hit your max time limit, so in the results that model will have "hit time limit" printed next to the final number; this is a sign that the result is probably not accurate.)

The Makefile saves just the results, without the progress reports, to tmp/bench.txt for easy retrieval.

Accurate benchmarking is difficult and frustrating. Your results will be more reliable if you quit all other open apps and turn off or unplug your computer's network connection. If you're on Linux or Mac OS X, it's better if you run the benchmarks from the console with no GUI processes whatsoever active on the machine at all. On Linux, kill X11. On Mac OS X, kill the window server by logging out, and then from the login screen, press option-down-arrow followed by option-return, then type `>console` for your user name; the GUI will quit and you should get a plain-text login prompt.

Again, running benchmarks in the GUI isn't recommended if you want accurate numbers, but sometimes it's informally useful to get a ballpark figure when running in the GUI, so a primitive exists for that purpose. It takes a time limit argument in seconds.
 * `__bench`: load the model first, then do e.g. `__bench 30 300` or `__bench 10 30`

=== Model checksums ===

Model checksums make sure that when we change NetLogo, we don't inadvertently change the results of model runs. 

 * The file `test/modelchecks.txt` has a list of models and checksums. The first column is the model name; the second column is the checksum of the world after running the model's preview commands, and the third column is the checksum of the contents of the 2D view after running the model's preview commands. 

 * To check current checksums against the values saved in `modelchecks.txt`, type `make test-checksums`

 * `make checksum` adds an entry for a new model, or updates the entry of a model in `modelchecks.txt`. It runs the preview commands for the model and calculates both a checksum of the world and of the contents of the view. Type, for example, 
  make checksum ARGS="models/Sample\ Models/Biology/Wolf\ Sheep\ Predation.nlogo"

 * To generate new checksums for the entire library, type `make checksums`

=== HubNet stuff ===

 * The reporters `__hubnet-in-q-size` and `__hubnet-out-q-size` will tell you if HubNet's internal queues are getting backed up

 * A "robo-client" is available for testing HubNet models: it simulates a human  participant by randomly generating button clicks, slider moves, etc. in the  client interface; open a robo-client with __hubnet-robo-client num; where num is the number of milliseconds between  client sends; contact the HubNet team for details

You can pass these command line arguments to HubNet:

 * `--robo num` opens a robo client that sends a widget change every num milliseconds.  if num is not specified, 500 is used.

 * `--ip hostname or ip` use a specified server as the host  of a simulation

 * `--id user-id` enters user-id into the user name field

If both --ip hostname or ip and --id  user-id are present, the client connects automatically using these parameters.  You don't have to press the enter in the client.  This is useful for automating runs.

 * `__hubnet-broadcast-user-message` and `__hubnet-send-user-message` are analogous to user-message to all clients and one client respectively
 * `__hubnet-create-client` creates a local client. this is the same as pressing the Local button in the HubNet Control center. an 'invisible' client is created in headless. 
 * `__hubnet-send-from-local-client` client-name tag value (Headless only) - send a message from a local client to the server
 * `__hubnet-set-view-mirroring` on-or-off (only tested in Headless) - takes a boolean argument and turns view mirroring on or off.  
 * `__hubnet-wait-for-clients` nr-clients-to-wait-for timeout - waits up to timeout ms for the specified number of clients to connect. throws an exception if that number of clients didn't connect before the timeout.
 * `__hubnet-wait-for-messages` nr-messages-to-wait-for timeout - waits up to timeout ms for the specified number of messages to arrive. throws an exception if that number of messages didn't arrive before the timeout.
