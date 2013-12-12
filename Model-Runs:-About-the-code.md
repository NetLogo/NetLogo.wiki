# General Architecture

In order to allow the replay of a whole model run, we needed to find a way of recording it that would allow reconstructing the visible state of the run at any point in time, while keeping memory and speed requirements inside a reasonable range.

Two different approaches were used to achieve that: “diffing” and “event sourcing”.

By “diffing,” we mean the computing of differences from one state to another. This approach is used to record changes in the visible state of turtles, links, patches, observer, world and the monitor widgets. Those changes are modeled as “births,” “deaths,” and “updates.” The state of the simulation is only scanned for differences when display updates are requested. Those differences are then serialized in memory in a compact custom binary format. The main advantage of this method was that it could be implemented with minimal changes to the core NetLogo engine.

Changes to plots and to the drawing layer, on the other hand, are handled by a separate technique known as “event sourcing.” Whenever something affecting a plot or the drawing layers happens in a simulation, an “action” object describing this change is generated. These objects are stored in “action buffers” and grabbed besides the computed differences when a display update is requested.

Event sourcing has one significant advantage over diffing: it does not require scanning the whole state of the model to detect changes. Implementing it, however, required significant modifications to the subsystems involved. Both plotting and drawing are fairly well isolated subsystems and, as such, good test cases for implementing event sourcing. These implementations having been successful, the option of eventually extending the event sourcing model to other things (e.g., command center i/o?) is on the table.

# About the code itself

The code is in two new packages:

 * `org.nlogo.mirror` (headless)
 * `org.nlogo.review` (GUI)

### Mirroring

The data structures underlying model runs are defined in [Mirroring.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/main/org/nlogo/mirror/Mirroring.scala). See especially the case classes at the top of the file. The representation of recordable (“mirrorable”) objects, as defined by the `Mirrorable` trait, is simple and uniform. A mirrorable is just a collection of integer-indexed variables holding `AnyRef`s (`AnyRef` is Scala-ese for `java.lang.Object`).

Note that this code makes no reference to NetLogo specifics (turtles, patches, etc) and has no dependencies (besides the Scala standard library).

### Mirrorables

The generic mirroring code is connected to actual NetLogo agents in [Mirrorables.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/main/org/nlogo/mirror/Mirrorables.scala). This is where it is specified which agent variables are actually mirrored — currently, only those variables which directly affect the appearance in the agent in the view.

### Testing

Test code that exercises both Mirroring and Mirrorables is in [TestMirroring.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/test/org/nlogo/headless/TestMirroring.scala). Reading these test cases is a good starting point for seeing how the mirroring code is actually used.

### Serialization

Model runs are serialized to bytes both for writing to disk, and for storage in memory, to save RAM. The serialization format is custom. (We considered using a standard format like Protobuf or MsgPack but it seemed like more trouble than it would be worth. Gzipped JSON is also a possibility, but compression is CPU-intensive and small updates might not compress well.)

### Rendering

To replay model runs on the screen for the user, we need to render the constructed agent state using NetLogo's Java2D-based 2D renderer. The render knows how to render instances of `api.World`. In ordinary NetLogo it's rendering an actual `agent.World` (which implements the `api.World` interface), but in model runs we give it a “fake” World that's backed by the data from a model run. See [FakeWorld.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/main/org/nlogo/mirror/FakeWorld.scala) for all the (rather gory) details.

### Model-based tests

We have leveraged the existing NetLogo regression testing infrastructure to test the model runs code as well. [TestMirroringModels.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/headless/src/test/org/nlogo/headless/TestMirroringModels.scala) runs all of the several hundred models in our regression test suite (the same models used by TestChecksums), records the model runs, renders them using FakeWorld, and then checks that the resulting bitmap is pixel-for-pixel identical with the bitmap rendered from the real World.

### GUI

The model runs GUI code is in the `org.nlogo.review` package; the main file is [ReviewTab.scala](https://github.com/NetLogo/NetLogo/blob/modelruns/src/main/org/nlogo/review/ReviewTab.scala). `ReviewTab` has the GUI layouts; much of the interesting logic is in the `ReviewTabState` class which serves as an intermediary between the GUI code and the underlying mirroring code.

### Access from APIs

There isn't (yet?) any special provision in either API making access especially convenient, but it's certainly possible and actually pretty straightforward to write code that accesses the model run in memory. Look in `App.app.tabs` to find an instance of `ReviewTab`. From there you can access the `ReviewTabState` which contains a `ModelRun`. (ask on netlogo-devel if you need further info or assistance)