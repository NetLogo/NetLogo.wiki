NetLogo's extensions facility allows NetLogo's capabilities to be extended from Java, Scala, and other JVM languages.
See the [Extensions](http://ccl.northwestern.edu/netlogo/docs/extensions.html) section of the NetLogo User Manual and the guide to the [[Extensions API]].

For other sorts of add-ons and tools for NetLogo, see [Resources](http://ccl.northwestern.edu/netlogo/resources.shtml).

The CCL has authored a number of extensions that are bundled with NetLogo. Community members have also authored extensions. We encourage users to write their own extensions and share them.

## Sharing your extension

We strongly encourage authors to share their extensions with the community.  Even if your extension is not completely finished or documented, it may be still be useful to others. This wiki page is community-editable; please add your extension here. Better yet, you can make your extension easily accessible to the NetLogo community by getting it listed in the Extension Manager. For information on how to do that, see [this page](https://github.com/NetLogo/NetLogo-Libraries#netlogo-libraries).

## Bundled extensions

For descriptions of the extensions bundled with NetLogo, see the Extensions section of the NetLogo User Manual. Source code (Scala or Java) for the bundled extensions is hosted here on GitHub:

- [Arduino](https://github.com/NetLogo/Arduino-Extension)
- [Array](https://github.com/NetLogo/Array-Extension)
- [Bitmap](https://github.com/NetLogo/Bitmap-Extension)
- [Control Flow](https://github.com/qiemem/ControlFlowExtension/)
- [CSV](https://github.com/NetLogo/CSV-Extension)
- [GIS](https://github.com/NetLogo/GIS-Extension)
- [GoGo](https://github.com/NetLogo/GoGo-HID-Extension)
- [LevelSpace](https://github.com/NetLogo/LevelSpace)
- [Matrix](https://github.com/NetLogo/Matrix-Extension)
- [Network](https://github.com/NetLogo/NW-Extension)
- [Palette](https://github.com/NetLogo/Palette-Extension)
- [Profiler](https://github.com/NetLogo/Profiler-Extension)
- [R](https://github.com/NetLogo/R-Extension)
- [Rnd](https://github.com/NetLogo/Rnd-Extension)
- [Sound](https://github.com/NetLogo/Sound-Extension)
- [Table](https://github.com/NetLogo/Table-Extension)
- [Vid](https://github.com/NetLogo/vid)
- [View2.5D](https://github.com/NetLogo/View2.5D)


## Other CCL extensions

Note: Due to low adoption for some of these extensions, we do not plan to update all of them to work with NetLogo 6. If you use one or more of the extensions listed in this table and would like to see it upgraded to 6.x, please send an email to our [feedback address](mailto:feedback@ccl.northwestern.edu).

| Name           | Description | Author(s) | Info | Download  |
|:---------------|:------------|:----------|:-----|:----------|
| **Custom-Logging** | Allows for programmatic logging | Jason Bertsche | [Info](https://github.com/NetLogo/Custom-Logging-Extension/#readme) | [Download 5.X](https://github.com/NetLogo/Custom-Logging-Extension/releases) |
| **eXtraWidgets** | Allow creating tabs and putting custom widgets in them through code. | Nicolas Payette | [Info](https://github.com/CRESS-Surrey/eXtraWidgets#readme) | [Download 5.x](https://github.com/CRESS-Surrey/eXtraWidgets/releases/tag/v1.1.0) |
| **Goo**        | Manipulates the GUI widgets in NetLogo's Interface tab from NetLogo code. | Seth Tisue, Eric Russell | [Info](https://github.com/NetLogo/Goo-Extension/#readme) | [Download 5.x](https://github.com/downloads/NetLogo/Goo-Extension/goo-20120119.zip) |
| **Gradient**   | Introduces the `scale` primitive into NetLogo, for allowing the creation of color gradients. | Daniel Kornhauser | [Info](https://github.com/NetLogo/Gradient-Extension/#readme) | [Download 5.x](https://github.com/downloads/NetLogo/Gradient-Extension/gradient-20120131.zip) (see palette extension) |
| **Gst-Video**  | A video extension for NetLogo based on the open source media framework GStreamer. | Sam Cedarbaum, Jason Bertsche | [Info](https://github.com/NetLogo/Gst-Video-Extension#readme) | [Windows 5.x](http://ccl.northwestern.edu/devel/gst-video-windows-0c63f02.zip)<br>[Mac OS 5.x](http://ccl.northwestern.edu/devel/gst-video-mac-0c63f02.zip) |
| **K-Means**    | Allows basic k-means clustering | Nicolas Payette | [Info](https://github.com/NetLogo/K-Means-Extension#readme) | [Download 5.x](https://github.com/NetLogo/K-Means-Extension/releases) |
| **Landscapes**    | For creating continuous function optimization problem landscapes | Nicolas Payette | [Info](https://github.com/NetLogo/Landscapes-Extension#readme) | [Download 5.x](https://github.com/NetLogo/Landscapes-Extension/releases) |
| **Props**      | Allows you to read and write Java system properties from within NetLogo. | Jason Bertsche | [Info](https://github.com/NetLogo/Props-Extension#readme) | [Download 5.x](http://ccl.northwestern.edu/devel/props-075a6d15.zip) |
| **Python** | Allows you to run Python code from NetLogo. It works with both Python 2 and 3, and should work with almost all Python libraries. | Bryan Head | [Info](https://github.com/NetLogo/Python-Extension/blob/master/README.md) | [Download 6.x](https://github.com/NetLogo/Python-Extension/releases/latest) |
| **RayTracing** | Interfaces with POV-Ray ray tracing rendering engine. | Rumou Duan, Forrest Stonedahl | [Info](https://github.com/fstonedahl/RayTracing-Extension#readme) | (see [info 5.x](https://github.com/fstonedahl/RayTracing-Extension#readme)) |
| **Rnd**        | Adds primitives for doing weighted random selection. | Nicolas Payette | [Info](https://github.com/NetLogo/Rnd-Extension#readme) | [Download 5.x](https://github.com/NetLogo/Rnd-Extension/releases) (bundled in NetLogo 6) |
| **Runs**       | Interacts with the (yet unreleased) [Model Runs](https://github.com/NetLogo/NetLogo/wiki/Model-runs) feature | Nicolas Payette | [Info](https://github.com/NetLogo/Runs-Extension#readme) | [Download](https://github.com/NetLogo/Runs-Extension/releases) |
| **Shell**      | Invokes external shell commands, reads and sets environment variables. | Eric Russell | [Info](https://github.com/NetLogo/Shell-Extension/#readme) | [Download 5.x](https://github.com/downloads/NetLogo/Shell-Extension/shell-5.0.zip), [Download 6.x](https://github.com/NetLogo/Shell-Extension/releases/download/6.0.1/shell.zip)|
| **Speech**     | Speech-synthesis for Mac OS X. | Andrei Scheinkman | [Info](https://github.com/NetLogo/Speech-Extension#readme) | (see [info](https://github.com/NetLogo/Speech-Extension#readme)) |
| **Test**       | Allows writing unit tests in NetLogo. | Josh Cough | [Info](https://github.com/NetLogo/Test-Extension#readme) | (see [info](https://github.com/NetLogo/Test-Extension#readme))
| **URL**        | Does HTTP GET and POST from NetLogo code. (Now superseded by the [Web extension](https://github.com/NetLogo/Web-Extension#readme)) | Forrest Stonedahl | [Info](https://github.com/NetLogo/URL-Extension?#readme) | [Download 5.x](https://github.com/downloads/NetLogo/URL-Extension/url-for-NetLogo-5.0beta4.zip) |
| **VRML**       | Creates VRML files from NetLogo. | Forrest Stonedahl | [Info](https://github.com/NetLogo/VRML-Extension#readme) | (see [info 5.x](https://github.com/NetLogo/VRML-Extension#readme)) |
| **Web**        | Allows you to import/export all sorts of NetLogo-specific data over HTTP, and overall allows you to make HTTP requests to your heart's content. | Jason Bertsche | [Info](https://github.com/NetLogo/Web-Extension#readme) | [Download 5.x](http://ccl.northwestern.edu/devel/web-e1476d6f.zip) |
| **Wiimote**    | Interfaces with the Nintendo Wiimote. | Michelle Wilkerson-Jerde, Gregory Dam, Nathan Holbert | [Info](https://github.com/NetLogo/Wiimote-Extension#readme) | (see [info 5.x](https://github.com/NetLogo/Wiimote-Extension#readme)) |

## Community extensions

### Auction

_by Mike Tamillow @ Unicorn Markets_

Extension implementing a discrete-time auction to find an ideal price for all fills and execute fills during a market clearing event. Transactional currencies and assets are defined by the user allowing trades to be conducted where an asset in one market becomes a currency in another market. Currently, only supports the return of the traded market-price data and volume during the most recent clearing event. Advancements include digesting data in discrete time from continuous time, providing more detailed resultant data, giving users the option to keep or delete orders (currently deletes all every clear), and giving priority to standing orders on this criteria.

Auctions in multi-agent simulations are a field of study under [Agent-Based Computational Economics](http://www2.econ.iastate.edu/tesfatsi/ace.htm) and application to industry is the practice of [Unicorn Markets](http://www.unicornmarkets.com/)

* [info](https://github.com/UnicornMarkets/Auction/blob/master/examples/FinalPoster.pdf)
* [download](https://codeload.github.com/UnicornMarkets/Auction/zip/v1.0)
* [source](https://github.com/UnicornMarkets/Auction)

### DBSCAN

_by Christopher Frantz_

The extension `dbscan` facilitates unsupervised clustering of agents and patches using the density-based clustering algorithm DBSCAN. Clustering can be performed based on specified agent/patch variables or by location.

* [info](https://github.com/chrfrantz/NetLogo-Extension-DBSCAN#readme)
* [download](https://github.com/chrfrantz/NetLogo-Extension-DBSCAN/releases)
* [source](https://github.com/chrfrantz/NetLogo-Extension-DBSCAN/)

### Dist

_by Nicolas Payette_

The `dist` extension makes it easy to plot frequency distributions and complementary cumulative distribution functions in NetLogo.

 * [info](https://github.com/nicolaspayette/DistExtension#readme)
 * [download](https://github.com/nicolaspayette/DistExtension/releases)
 * [source](https://github.com/nicolaspayette/DistExtension/)

### Vector View

_by Ahmad Esmaeili_

This extension enables exporting models' current view to a vector image file. The supported formats are EPS, PDF, and SVG.

 * [info](https://github.com/aesmaeili/vectorview#netlogo-vectorview-extension)
 * [download](https://github.com/aesmaeili/vectorview/blob/master/releases/vectorview.zip)
 * [source](https://github.com/aesmaeili/vectorview/src/)

### FactBase

_by Ruth Meyer_

Extension providing a new data type: a structured set of data called a "fact base". A fact base can be thought of as a table of named columns (fields), where each row comprises an entry (fact).

* [info/download](http://cfpm.org/discussionpapers/154/factbase-a-netlogo-extension)
* [source](https://github.com/ruthmore/netlogo-factbase)

### Fuzzy Logic

_by Luis R. Izquierdo & Marcos Almendres_

Extension that facilitates the use of fuzzy sets and fuzzy logic within NetLogo.

 * [info](https://github.com/luis-r-izquierdo/netlogo-fuzzy-logic-extension#readme) 
 * [download](https://github.com/luis-r-izquierdo/netlogo-fuzzy-logic-extension/releases) (for NetLogo 5.x and 6.x)

### NetLogo-FEBio

_by Matt Biggs_

An example code-base for integrating NetLogo with FEBio (a software package for finite element analysis).

 * [info](https://github.com/mbi2gs/netlogo-febio/wiki)
 * [download](https://github.com/mbi2gs/netlogo-febio/archive/master.zip)


### OSC

_by Rodrigo F. Cadiz, Marco Colasso, Byron Christodoulou & Teodoro Dannemann_

Updated for Netlogo 6.x. Provides primitives to send data from NetLogo models via OSC (Open Sound Control) to third party applications.

 * [info & download](https://github.com/teo523/netlogo-osc)

### Queue

_by Ruth Meyer_

Extension providing a new data type: a queue with time-weighted statistics. This is a commonly used component in discrete event simulations, particularly in models of queueing systems.

* [info/download](http://cfpm.org/discussionpapers/200/queue-a-netlogo-extension)
* [source](https://github.com/ruthmore/netlogo-queue)


### SQL

_by Jan Blom, Rene Quakkelaar and Mark Rotteveel_

JDBC based extension for accessing databases using SQL queries. Supports MySQL and PostgreSQL out of the box, with generic support for other JDBC-compatible databases.

 * [info/downloads](http://code.google.com/p/netlogo-sql/) (for NetLogo 5.x and 4.1)

### IODA

_by Sebastien Picault and Philippe Mathieu_

Provides a NetLogo implementation of the ['Interaction-Oriented' Methodology](http://www.springer.com/alert/urltracking.do?id=L1bab30M809689Sad5c9ec) for the design of multiagent simulations. In this method, the behaviors involved in the model can be designed independently from the specificities of the agents, and expressed through abstract condition/action rules ('interactions' written in a text file), which are processed afterwards by a generic simulation engine. The way agents interact one with another is also described through a text file which is loaded during setup.

The package consists of:

* a jar-based extension which defines all objects required for building an interaction-based simulation
* a netlogo include file (.nls) which defines a simulation engine, compliant with the IODA approach
* several programming examples
* a detailed documentation with a step-by-step tutorial

* [infos/download](http://www.lifl.fr/SMAC/projects/ioda/ioda_for_netlogo/) (for NetLogo 5.x and 4.1)

### CogLogo

_by François Suro_ (suro@lirmm.fr)

Provides a NetLogo implementation of the Cogniton architecture, which focuses on the design of multiagent simulations of complex socio-cognitive systems. 

* [info](https://github.com/suroFr/CogLogo/blob/master/readMe.txt)
* [download](https://github.com/suroFr/CogLogo/tree/master/Dists)
* [source](https://github.com/suroFr/CogLogo/tree/master/CogLogo)
### R

_by Jan C. Thiele and Volker Grimm_

Allows the interchange of data with R and the call of R functions from NetLogo.

 * [info/downloads](http://r-ext.sourceforge.net/) (for NetLogo 5.x, 4.1, and 4.0)

### BMPSprites

_by Thomas Dickerson_

Exposes tools for loading and working with rasterized sprite sheets. Supports scaling, "chromakey"-style tinting to make select regions match turtle colors, and flipping of sprites.

* [info/downloads](https://github.com/elfprince13/NLBitmapSprites) (for NetLogo 5.x)

### Graphics

_by J. McKenzie Alexander_

Exposes a number of Java Graphics2D commands for drawing on the drawing layer.

 * [info/downloads](http://evolve.lse.ac.uk/NetLogo/extensions/Simulations-NetLogo%20Extensions.php) (for NetLogo 5.x)

### MIDI

_by Martin Dobiasch_

Offers more complete support for MIDI than the bundled sound extension.

 * [info/downloads](http://mado89.github.com/midi-for-netlogo/) (for NetLogo 5.x and 4.1)

### Pathdir

_by Charles Staelin_

An extension for working with files and directories in NetLogo.

Pathdir provides tools for finding the name of the current model, the current working, user and model directories; creating, moving, renaming, identifying and deleting directories; and listing the contents of directories. Pathdir also allows one to find the size and modification date of files. **Use Pathdir v3.1 for NetLogo 6.1, Pathdir v3.0 for NetLogo 6.0, and Pathdir v2.0 for NetLogo 5.x.**

 * [info/downloads](https://github.com/cstaelin/Pathdir-Extension/releases) (for NetLogo 5.x, 6.0 and 6.1)

### Random Number Generators

_by Adam MacKenzie_

An extension that allows for designation of multiple independent random number streams, and broadens the type of random distributions available for use.

 * [info/downloads](https://github.com/AFMac/rngs)  (for NetLogo 5.x)

### Mixed Integer Linear Program (MILP) Solver

This is an extension that integrates functionality from the lp_solve MILP library into NetLogo.  Optimizations can be in the form of max or min problems.  Distribution files include an example .nlogo file with explanations of syntax.

 * [info/downloads](https://github.com/AFMac/NetLogoLPSolver)

### String

_by James Steiner_

Extends NetLogo to include several useful string-manipulation primitives (a la the Java standard library).

 * [info/downloads](https://github.com/NetLogo/String-Extension/) (for NetLogo 5.x)

### Arduino

_by Zach Haga_

Lets you use an Arduino board with NetLogo

 * [info](https://github.com/zhaga/NetLogo-Arduino-extension)

### numanal (numerical analysis)

_by Charles Staelin_

This extension provides a number of primitives for finding the roots and minima of single variable equations, the minima of multi-variable equations, and the roots of systems of n equations in n variables.  For single variable equations the extension provides the Brent algorithms for finding minima and roots.  For single equations in several variables the extension uses the simplex algorithm for finding the minimum.  Finally, for systems of n equations in n unknowns, the extension includes the Newton and Broyden algorithms for finding the n-dimensional root.  

This extension assumes that functions can be passed to it in the form of NetLogo tasks (reporters), and therefore works only with NetLogo version 5.  Several of the primitives are written to use matrix algebra and so also require the Jama Matrix class of java methods for performing linear algebra.  The Jama-1.0.2.jar file, distributed with this package, must be placed in the same directory as the numanal.jar file.  

* [info/downloads](http://sophia.smith.edu/~cstaelin/NetLogo.html) (for NetLogo 5.x)

### NetProLogo (NetLogo + Prolog)

_by Juan Galán Páez_

NetProLogo (NetLogo + Prolog) is a NetLogo extension that allows to run Prolog inside NetLogo in order to add the good Prolog features about reasoning to NetLogo agents (turtles, links and patches... or the observer). On May 2015 we have published a new version based on SWI-Prolog engine.

* [info/downloads](https://github.com/jgalanp/NetProLogo/releases) (NetLogo 5.x + SWI-Prolog 6.x).

### stats (some statistical procedures)

_by Charles Staelin_

The “**stats**” extension provides basic statistical functions for data generated within NetLogo models.  **stats** maintains an internal data table of observations on an arbitrary number of variables and allows the user to find such statistics for the data as the means, medians, quantiles, percentiles, standard deviations, and variance-covariance and correlation matrices; to regress one or more variables on another; and to forecast the value of any variable into the future based on past observations.  Regression statistics include R2, Adjusted R2,  F and the probability of F, and for each of the coefficients, the standard error, T statistic and probability of the T statistic.  **stats** also provides values of and the areas under the normal, log-normal, student, binomial, gamma, beta and Chi-Square distributions, and, for some, their inverses.

Although **stats** can be used to analyze the overall results of a run of a model, it is intended mostly for the use of “smart” agents who gather and analyze data in order to make decisions.  Agents can maintain their private data tables, or use tables shared as globals, or both.

* [info/downloads](https://github.com/cstaelin/Stats-Extension/releases) (for NetLogo 6.1, 6.0 and 5.x)

### uneof

_by Marshall Abrams_

When NetLogo is reading a file and encounters the end of the file, it assumes that this point in the file will always be the file's end, and that data will never be added.  This extension adds the file-at-end-now? reporter, which can be used instead of NetLogo's file-at-end?.  If new data is added to a file subsequent to an encounter with the end of file, calling file-at-end-now? allows NetLogo to read the new data.

Requires

* [info/downloads](https://github.com/mars0i/uneof) (for NetLogo 5.x)

### time

_by Colin Sheppard and Steve Railsback_

The extension provides tools for common date and time operations, discrete event scheduling, and using time-series input data.

* [info/downloads](https://github.com/colinsheppard/time/) (for NetLogo 6.x, 5.x)

### gs (GraphStream)

_by Stefan Balev_

This extension connects NetLogo to other applications supporting the [NetStream](https://github.com/graphstream/gs-netstream) protocol, such as [GraphStream](http://graphstream-project.org/)-based applications. NetLogo agents can use its primitives to send graph events. By receiving and processing these events, the external application can maintain and analyze a dynamic graph view of a NetLogo simulation. The nodes of this graph correspond to the turtles and its edges are the links between them. The agents can also receive graph events from external applications and use them to take their decisions.

* [info/downloads](https://github.com/graphstream/gs-netlogo/wiki) (for NetLogo 5.x)

### NetCDF

_by David Kaplan_

Extension for reading data from NetCDF files (.nc extension; often used for atmospheric or oceanographic data) into NetLogo.  The extension is able to read data from multiple NetCDF files into nested NetLogo lists.

* [info/download](https://groups.google.com/d/topic/netlogo-devel/XKR6Pn2F2ms/discussion)

### MATLAB

_by Matt Biggs_

Extension for accessing [Matlab](http://www.mathworks.com/products/matlab/) from a NetLogo script. Includes primitives for passing data back and forth between NetLogo and Matlab, and the evaluation of any valid Matlab commands, including running scripts and packages available in the user's Matlab environment.

* [info/download](https://github.com/mbi2gs/netlogo-matlab-extension/wiki)

### Soundx

_by Eyal Ofeck, Sharona T. Levy , Orly Lahav_

The soundx extension enables playing audio files concurrently. It also enables control of gain and pan. This ability can enrich a model with very nice sound effects, having full control of the stereo 'location'(left <-> right) of the sound and its volume which could give the user the feeling of depth or distance within the NetLogo spatial.

* [info/downloads](https://github.com/eyalof/soundx-files) (for NetLogo 5.x)


### File

_by Andreas Ihrig (alias RoboMod)_

Provides new file interactions. So far implemented are filtering file extension for user dialog and reading/managing zip files.

 * [info](https://github.com/RoboMod/NetLogo-File-Extension)
 * [downloads](https://github.com/RoboMod/NetLogo-File-Extension/releases)

### Graph6

_by Erika Suárez, Andrés Ricardo_

Export a network to a graph6 format file.

 * [info](https://github.com/erikasv/NetLogo-graph6)
 * [download](https://github.com/erikasv/NetLogo-graph6/releases)

### OWL

_by Gary Polhill_

Export the state and structure of the model as an OWL ontology

  * [info](http://jasss.soc.surrey.ac.uk/18/2/15.html)
  * [see also](http://jasss.soc.surrey.ac.uk/18/2/14.html)
  * [download](https://github.com/garypolhill/netlogo-owl)

### Bitstrings

_by Gary Polhill_

Create and work with bitstrings (strings of 1s and 0s) in NetLogo models

  * [info/download](https://github.com/garypolhill/netlogo-bitstring)

### ActiveMQ

_by Fernando Ribeiro_

Supports communication with [Apache ActiveMQ](http://activemq.apache.org/).

 * [info/download](https://github.com/fribeiro1/ActiveMQ-Extension)

### Symbolic Dynamics

_by Dave Dixon_

This extension provides the capability to record state symbols, report state symbol statistics real-time, 
and output the symbolic trajectory in a form that allows comparison across multiple models or runs. Includes a version of the Heatbugs model from the NetLogo Library the includes symbolic dynamics monitors. 

In symbolic dynamics, each unique state of the system is represented by a distinct symbol. In this implementation, the distinct symbols are short character strings similar to genome sequences. When a system goes through of series of states, the saved string of state symbols is called a symbol trajectory.

The symbolic dynamics extension adds a system-state viewpoint to a NetLogo simulation. The user defines one or more state variables, then saves the current state symbol. The extension also provides a number of real-time statistics about the symbol trajectory.

 * [documentation](http://drdangerousdave.bitbucket.org/symbolicdynamics.html)
 * [browse/download](https://bitbucket.org/DrDangerousDave/symbolicdynamics)

## For NetLogo 4.1 only

The following extensions are not yet available for NetLogo 5.x.

### Linear Programming Solver

_by Adam MacKenzie_

Calls out to LPsolve55 mixed-integer linear programming solver.

This is an extension that integrates functionality from the lp_solve MILP library into NetLogo.  Optimizations can be in the form of max or min problems.  Distribution files include an example .nlogo file with explanations of syntax.

 * [info/download](https://github.com/AFMac/NetLogoLPSolver) (for NetLogo 4.1)

### SynthExtension

_by Toby Gilham_

Produces sound from NetLogo without using sound files or MIDI.

The extension currently allows for 2 different types of sound generation, simple tones with a duration and wave front interpretation. It is all written in Java and uses a separate thread to handle the sound generation.

 * [download](http://ccl.northwestern.edu/netlogo/4.1/extensions/SynthExtension.zip) (for NetLogo 4.1)

### nlboris

_by Simon Lynch_

Enables NetLogo agents to send messages to/from other NetLogo agents.

The download contains:

 * a `README` file describing the other files used 
 * `nlboris.jar` – the extension
 * two PDF files (a tutorial & a reference guide)
 * three models which use the extension --- these are examples used in the tutorial to illustrate how the extension works

To get an overview please check the tutorial & the models.

 * [download](http://ccl.northwestern.edu/netlogo/4.1/extensions/nlboris.zip) (for NetLogo 4.1)

### Multiview

_by Jan C. Thiele_

Adds further windows for displaying patches.

It is possible to define a patch variable, which should be used for colorization. Therefore it can be used to visualize more than one patch-variable at a time (it can’t visualize turtles currently). The colorization can be actualized in each simulation step and there is a reduced set of right-mouse-click functions available (export to graphics file, inspect patch x y). The settings of the view about the size and number of patches is used for each extra view-window.
 
I used this stuff to visualize vegetation cover degrees of patches on different vertical layers in a forest and tested it with NetLogo v 4.1 and 4.1.1 (on Win XP and Ubuntu). The zip-file contains the extension, the source code, a html documentation and a simple example.

 * [download](http://ccl.northwestern.edu/netlogo/4.1/extensions/multiview.zip) (for NetLogo 4.1)

### BDI and FIPA ACL

_by Ilias Sakellariou, Petros Kefalas, and Ioanna Stamatopoulou_

Supports development of goal-oriented agents that communicate using FIPA-ACL messages.

 * [info/downloads](http://users.uom.gr/~iliass/projects/NetLogo/) (for NetLogo 4.1)

### MySQL

_by Yuelei Li_

This extension for accessing MySQL databases can execute SQL commands such as select, insert, update, etc.

 * [download](http://ccl.northwestern.edu/netlogo/4.1/extensions/mysqlExtension.rar) (for NetLogo 4.1)

### Random Number Generators

_by Adam MacKenzie_

Includes all of the core NetLogo probability distributions, as well as Negative Binomial and Beta distributions.

Broadens the scope of Dr. O'Sullivan's "Multiple Random Number Generator".

Usage is as follows:

 * `rngs:init` clears all random number generators
 * `rngs:set-seed <stream_id> <seed>` creates a random number generator with identifier `<stream_id>` with a seed value (positive integer) of `<seed>`.  Seeds of zero will be seeded from the system clock.

Probability distribution declarations are below.  A random number generator must be created with the `rngs:set-seed` command prior to use below.

 * `rngs:rnd-float <stream_id> <range>` returns a uniform number between (0, range)
 * `rngs:rnd-norm <stream_id> <mean> <std-dev>`
 * `rngs:rnd-poisson <stream_id> <mean>`
 * `rngs:rnd-gamma <stream_id> <alpha> <lambda>`
 * `rngs:rnd-exponential <stream_id> <mean>`
 * `rngs:rnd-negbinomial <stream> <trials> <p(success)>`
 * `rngs:rnd-beta <stream_id> <alpha> <beta>`

 * [download](http://ccl.northwestern.edu/netlogo/4.1/extensions/rngs.zip) (for NetLogo 4.1)

### jGE (Java Grammatical Evolution)

_by Loukas Georgiou_

Allows NetLogo users to get familiar with and use Grammatical Evolution in their models.

The jGE NetLogo v2.0 is a jGE (Java Grammatical Evolution) library extension for NetLogo 4.1. The jGE library ([link](http://www.bangor.ac.uk/~eep201/jge)) was the first implementation of Grammatical Evolution in Java.

Another goal of this extension is to allow people interested in Evolutionary Computation to use Evolutionary Algorithms (like Grammatical Evolution) directly within a modelling environment like NetLogo for the evolution of the morphology and behaviour of agents.

Just unzip the following archive to the extensions folder and you can use the Grammatical Evolution algorithm in your NetLogo models.

The zip archive includes also:

 * Documentation and Manual
 * Source code
 * Demonstration model
 * jGE Library
 * Demo BNF grammars

 * [download](http://ccl.northwestern.edu/netlogo/4.1/extensions/jge.zip) (for NetLogo 4.1)

### Agentlist

_by FliegenderFisch_

Converts an agentset to a list of agents with a simple primitive `agentset-to-list`.

_Note:_ I just figured out that one could do the same by using `sort agentset` which reports a (sorted) list of agents. I will leave the file up for download in case someone is interested in this code as a start for his own extension.

 * [download](http://www.muffel.org/devel/nlogo/agentlist/agentlist.tar.gz) (for NetLogo 4.1)

## for NetLogo 4.0      

see this [separate page](http://ccl.northwestern.edu/netlogo/extensions_40.shtml)

Note that 4.0 extensions don't work with 4.1 or 5.0 (unless they are recompiled).