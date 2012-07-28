We're making model runs be artifacts that can be recorded, replayed, saved to disk, emailed, etc.

## How to run

Development work is happening on the `modelruns` and `runsgui` branches. The former is headless only, the latter has a GUI.

Here's how to build and run the `runsgui` branch:

```text
% git clone -b runsgui git://github.com/NetLogo/NetLogo.git nl.runsgui
% cd nl.runsgui
% git submodule update --init
% ./sbt all
% ./sbt run
```

The last command should launch the GUI.  It's also the only command you need to repeat in order to launch it again.

Review tab is third.  Recording of model runs is automatic.

Note that `runsgui` is branched off the `core` branch, so not all NetLogo features are present.  For example, you'll probably notice right away that the Models Library dialog is missing.  But you can open models with e.g.  `___fire` (three underscores), or just use File —> Open.

## What's coming soon

Development priorities are at [[ABMPLUS Priorities]]