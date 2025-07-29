
# Magic Model Matcher
___sometext <cr> in the command center will open a dialog with all the model names that match 'sometext'. If only one model matches it is opened. No spaces are allowed.

The examples below are useful for smoke testing.

```text
Each line has
- __<model-text>
- <feature-tested>
- <model-name> (optional)
- optional <instructions> below
```

## Test Features
- ___breeds (breeds)
- ___User (User Interaction)
- ___3D (3D View) 3D Shapes Example
    - to enter 3D View ctl/cmd-shift T
- ___wolf (BehaviorSpace)  Wolf Sheep Predation
    - cmd/ctl-shift-B for behaviorspace
    - pick experiment (e.g. New BehaviorSpace Features)
    - specify output options
    - turn off view related checkboxes (optional)
    - look at output files
- ___logistic (System Dynamics) Logistic Growth
    - create a system dynamics model ctl/cmd-shift-D
    - See [documentation](https://ccl.northwestern.edu/netlogo/docs/systemdynamics.html) for more information.

## Extensions
- ___arduino (arduino extension)
    - After setup, you need an arduino board to do more.
- ___csv (csv extension) 
- ___gis (gis extension)
- ___matrix (matrix extension)
- ___nw (nw extension) NW General Examples
    - do setup
    - set preferential attachment
    - layout
- ___color (palette extension)  Color Bubbles, Color Painting, or Color Reveal.
- ___profiler (profiler extension)
    - follow the numbered steps
- ___model (ls extension)  Model Visualizer and Plotter Example
- ___py (py extension)
- ___rnd (rnd extension)
- ___beat (sound extension)
    - setup
    - load file
    - go
- ___table (table extension)
- ___discrete (time extension 
- ___2.5d (view2.5d extension)


## NetLogo 3D

Try all the buttons at bottom of the 3D view window.
Pick a model directly from the Models library or open one from command line.

- ___Bouncing
- ___Trails
- ___Turtle
- ___Network (nw extension)

## Hubnet Client
See the [documentation](https://ccl.northwestern.edu/netlogo/docs/hubnet.html) for details.


- Open NetLogo application
- Open one of the Hubnet models
- Open Hubnet client application
- Fill in User name
- Click the activity
- Click Enter
- In the NetLogo application click setup, go

BehaviorSearch (File->Examples select file, click Open, Click Run BehaviorSearch, Click Start Search


extra for LevelSpace
___parent
Parent Model Example
setup
create a child model
  choose a child model - such as Sample Models -> Biology -> Ants - needs to have a setup and a go procedure
                                 Code Examples -> Bounce Example
repeat if desired
setup child models
go
Use the menu such as LevelSpace -> Edit Open Models


Known issue: error if you use level space before profiler
Extension exception: The profiler extension requires the NetLogo bytecode generator, which is currently turned off. See the org.nlogo.noGenerator property.
error while observer running PROFILER:START
  called by Button 'profiler:start'

for any model: preview commands editor cmd-shift-P
Known issue: Opening doc from app in Linux
https://github.com/NetLogo/NetLogo/issues/1718 (edited)

We were unable to open a browser on your system. This error can be reported to bugs@ccl.northwestern.edu
