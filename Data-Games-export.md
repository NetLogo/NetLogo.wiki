In the context of the [InquirySpace](http://www.concord.org/projects/inquiryspace) project, as an experiment, on a branch, we added a new output format to BehaviorSpace: JSON, so you can analyze experiment results using [Data Games](http://www.kcptech.com/datagames/) ("a browser-based data analysis environment whose design is based on Fathom and TinkerPlots").

If anyone is curious what's involved with adding another output format to BehaviorSpace, the diffs are here:
https://github.com/NetLogo/NetLogo/compare/master...datagames. It also serves a little example of how to use the Lift-JSON library to generate JSON from Scala.  Sample output here: https://github.com/NetLogo/NetLogo/blob/564d33ea486864a8ef7f84a8eb86efc6026d8390/test/lab/fireWithDataGames-dg.json

## How to run it

For demo purposes, the easiest way is to use these pre-generated BehaviorSpace results, from the Fire model:

 * https://raw.github.com/NetLogo/NetLogo/564d33ea486864a8ef7f84a8eb86efc6026d8390/test/lab/fireWithDataGames-dg.json

The JSON is directly importable at http://is.kcptech.com (log in as
guest, choose Importer on the Game menu, then paste in the JSON data and
press the Import button).

If you want to generate and import your own BehaviorSpace data, then
you'll need a NetLogo.jar built off the datagames branch.  Here's a jar
you can use to replace the one in an existing NetLogo 5 installation:

 * http://cl.ly/0N140f0P1x1711380b2j

You'll also need to drop this jar into NetLogo's `lib` directory:

 * http://search.maven.org/remotecontent?filepath=net/liftweb/lift-json_2.9.1/2.4/lift-json_2.9.1-2.4.jar

Then when you run any BehaviorSpace experiment you'll be offered the choice of JSON as well as the two CSV formats (table and spreadsheet). Since this is just experimental code, the JSON option may not cope well if any your metrics generate non-numeric results.  (And there are probably other ways it breaks, too.)

## What to plot

You can try it with your own BehaviorSpace results, but if you're using the sample data above from the Fire model, good graphs to try are:

* X axis: density, Y axis: final (how much burned?)
* X axis: density, Y axis: steps (how long did it burn?)

and, opening the twistdown in the table to get access to sub columns:

* X axis: step, Y axis: percent burned (trajectories of all fires, showing length and speed together)

## How to build it

For the record, I built the above NetLogo.jar as follows:

```text
git clone https://github.com/NetLogo/NetLogo.git nl.datagames
cd nl.datagames
git checkout datagames
make NetLogo.jar
```
