The NetLogo devel team at Northwestern is making model runs be artifacts that can be recorded, replayed, saved to disk, emailed, etc. This is for possible inclusion in NetLogo 5.1 or some other future release.

This support exists both headless and in the NetLogo GUI.

It isn't connected to BehaviorSpace (for now) and (for now) only records visible state not the complete world state.

To learn how to record and review model runs from NetLogo's GUI, see:

* [[NetLogo's Review Tab: User Manual]]

The following pages give more information about the state of the project:

* [[Model Runs: About the code]]
* [[Model Runs: To Do]]

## How to run it

### Snapshot

Installers built June 5th, 2013 are available from:  
http://ccl.northwestern.edu/netlogo/5.1.0-M2/

### Compile from source

Development work is happening on the [modelruns](https://github.com/NetLogo/NetLogo/commits/modelruns) branch. This branch is occasionally merged onto master, so master usually has the most recent (semi-)stable version, and modelruns has the current development version.

Here's how to build and run the branch:

```text
% git clone -b modelruns https://github.com/NetLogo/NetLogo.git nl.modelruns
% cd nl.modelruns
% git submodule update --init
% ./sbt all
% ./sbt run
```

(substitute `master` for `modelruns` throughout if desired)

The last command should launch the GUI.  It's also the only command you need to repeat in order to launch it again.

To turn on recording, enable the **Review tab** from the **Tools** menu.

Having trouble? Ask questions on [netlogo-devel](http://groups.google.com/group/netlogo-devel).
