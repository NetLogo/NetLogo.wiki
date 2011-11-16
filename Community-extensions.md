NetLogo's extensions facility allows NetLogo's capabilities to be extended from Java, Scala, and other JVM languages.
See the [Extensions](http://ccl.northwestern.edu/netlogo/docs/extensions.html) section of the NetLogo User Manual.

## Sharing your extension

We strongly encourage authors to share their extensions with the community.  Even if your extension is not completely finished or documented, it may be still be useful to others. This wiki page is community-editable; please add your extension here.  (If you would like your extension to be hosted on a CCL server, write feedback@ccl.northwestern.edu.)

## Bundled extensions

Java (or Scala) source code for the Array, Table, Matrix, GoGo,
Profiler, Sound, GIS, Bitmap, QTJ, Sample, and Sample-Scala
extensions is hosted [here on GitHub](https://github.com/NetLogo).

## Community extensions

### BDI and FIPA ACL

_by Ilias Sakellariou, Petros Kefalas, and Ioanna Stamatopoulou_

Supports development of goal-oriented agents that communicate using FIPA-ACL messages.

[info/download](http://users.uom.gr/~iliass/projects/NetLogo/)

## Coming soon

<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel11" class="CollapsiblePanel">
  <div class="CollapsiblePanelTab" tabindex="0"> <ul><li><b>MIDI</b><i> by Martin Dobiasch</i>
      <div class="intro">More complete support for MIDI than the sound extension.....<a href="#">[more]</a></div>
      </li></ul></div>
  <div class="CollapsiblePanelContent">

[download](http://web.student.tuwien.ac.at/~e0828302/MidiNetLogo.tar.gz)

</div>
</div>

<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel10" class="CollapsiblePanel">
<div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>SynthExtension</b><i> by Toby Gilham</i>
<div class="intro">output sound from NetLogo without using files or MIDI...<a href="#">[more]</a></div>
</li></ul></div>


<div class="CollapsiblePanelContent">
<p>The extension currently allows for 2 different types of sound generation, simple tones
with a duration and wave front interpretation. It is all written in Java and uses a separate
thread to handle the sound generation.

[download](4.1/extensions/SynthExtension.zip)

</div>
</div>


<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel8" class="CollapsiblePanel">
<div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>nlboris</b><i> by Simon Lynch</i>
<div class="intro">enables Netlogo agents to send messages to/from other NetLogo agents...<a href="#">[more]</a></div>
</li></ul></div>


<div class="CollapsiblePanelContent">
<p>The download contains:
<ul>
<li>a README file describing the other files used 
<li>nlboris.jar – the extension
<li>two pdf files (a tutorial & a reference guide)
<li>three models which use the extension – these are examples used in the tutorial to illustrate how the extension works.
</ul> 

<p>To get an overview please check the tutorial & the models.

[download](4.1/extensions/nlboris.zip)

</div>
</div>


<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel7" class="CollapsiblePanel">
<div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>Multiview</b><i> by Jan C. Thiele</i>
<div class="intro">adds further windows for displaying patches...<a href="#">[more]</a></div>
</li></ul></div>


<div class="CollapsiblePanelContent"><p>It can add further windows which display the patches of the world. It is possible to define a patch variable, which should be used for colorization. Therefore it can be used to visualize more than one patch-variable at a time (it can’t visualize turtles currently).
The colorization can be actualized in each simulation step and there is a reduced set of right-mouse-click functions available (export to graphics file, inspect patch x y). The settings of the view about the size and number of patches is used for each extra view-window.
 
<p>I used this stuff to visualize vegetation cover degrees of patches on different vertical layers in a forest and tested it with NetLogo v 4.1 and 4.1.1 (on Win XP and Ubuntu).
The zip-file contains the extension, the source code, a html documentation and a simple example.

[download](4.1/extensions/multiview.zip)

</div>
</div>


<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel6" class="CollapsiblePanel">
<div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>Pathdir</b><i> by Charles Staelin</i>
<div class="intro"> an extension for working with directories in NetLogo... <a href="#">[more]</a></div>
</li></ul></div>


<div class="CollapsiblePanelContent"><p>Pathdir provides tools for finding the current working, user and model directories; creating, moving, renaming, identifying and deleting directories; and listing the contents of directories. 

[info/download](http://sophia.smith.edu/~cstaelin/NetLogo/pathdir.html)

</div>
</div>


<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel2" class="CollapsiblePanel">
<div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>Linear Programming Solver</b><i> by Adam MacKenzie</i>
<div class="intro">Calls LPsolve55 mixed-integer linear programming solver from within model.....<a href="#">[more]</a></div>
</li></ul></div>


<div class="CollapsiblePanelContent"><p>Roughly complete extension that calls LPsolve55 mixed-integer
linear programming solver from within model.  Assumes problem has been
formulate as a maximization problem, but allows user to declare
subset of variables within the problem as integer, and appears to work
as it should.  Source code, compiled extension and sample .nlogo
file with documentation is included.  Have also included the lpsolve
library that will be required to execute.

<p>for NetLogo 4.1:
[download](4.1/extensions/lpsolver_v4.x.zip)
<p>for NetLogo 5.0beta2:
<p class="download"><a href="4.1/extensions/lpsolver_v50beta2.zip">download</a></p>

</div>
</div>


<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel9" class="CollapsiblePanel">
<div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>MySQL</b><i> by Yuelei Li</i>
<div class="intro">Accesses MySQL databases......<a href="#">[more]</a></div>
</li></ul></div>


<div class="CollapsiblePanelContent"><p>This extension for accessing MySQL databases can execute SQL
commands such as select, insert, update, etc.

[download](4.1/extensions/mysqlExtension.rar)

</div>
</div>


<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel3" class="CollapsiblePanel">
  <div class="CollapsiblePanelTab" tabindex="0"><ul><li><b>Random Number Generators</b><i> by Adam MacKenzie</i>
    <div class="intro">Includes all of the core Netlogo probability distributions, as well as Negative Binomial and Beta
    distributions.....<a href="#">[more]</a></div>
   </li></ul></div>
  <div class="CollapsiblePanelContent"><p>Have broadened the scope of Dr. O'Sullivan's "Multiple Random
 Number Generator", and it now includes all of the core Netlogo
 probability distributions, as well as Negative Binomial and Beta
 distributions.

<p>Usage is as follows:

<ul class="PanelContentList">
<li><tt>rngs:init</tt> clears all random number generators
<li><tt>rngs:set-seed &lt;stream_id&gt; &lt;seed&gt;</tt> creates a random number generator with identifier <tt>&lt;stream_id&gt;</tt> with a seed value (positive integer) of <tt>&lt;seed&gt;</tt>.  Seeds of zero will be seeded from the system clock.
</ul>

<p>Probability distribution declarations are below.  A random number generator must be created with the <tt>rngs:set-seed</tt> command prior to use below.

<ul class="PanelContentList">
<li><tt>rngs:rnd-float &lt;stream_id&gt; &lt;range&gt;</tt> returns a uniform number between (0,range)
<li><tt>rngs:rnd-norm &lt;stream_id&gt; &lt;mean&gt; &lt;std-dev&gt;</tt>
<li><tt>rngs:rnd-poisson &lt;stream_id&gt; &lt;mean&gt;</tt>
<li><tt>rngs:rnd-gamma &lt;stream_id&gt; &lt;alpha&gt; &lt;lambda&gt;</tt>
<li><tt>rngs:rnd-exponential &lt;stream_id&gt; &lt;mean&gt;</tt>
<li><tt>rngs:rnd-negbinomial &lt;stream&gt; &lt;trials&gt; &lt;p(success)&gt;</tt>
<li><tt>rngs:rnd-beta &lt;stream_id&gt; &lt;alpha&gt; &lt;beta&gt;</tt>
</ul>

[download](4.1/extensions/rngs.zip)


</div>
</div>

<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel4" class="CollapsiblePanel">
  <div class="CollapsiblePanelTab" tabindex="0"> <ul><li><b>Shell</b><i> by Eric Russell</i>
      <div class="intro">Invoke external shell commands, read and set environment variables.....<a href="#">[more]</a></div>
      </li></ul></div>
  <div class="CollapsiblePanelContent">

[info/downloads](https://github.com/NetLogo/Shell-Extension/)

</div>
</div>

<!-- Collapsible Panel............................................................................ --> 
<div id="CollapsiblePanel5" class="CollapsiblePanel">
  <div class="CollapsiblePanelTab" tabindex="0"> <ul><li><b>jGE (Java Grammatical Evolution)</b><i> by Loukas Georgiou</i>
        <div class="intro">The goal of this extension is to allow both NetLogo users to get familiar with
        and use Grammatical Evolution within their models.....<a href="#">[more]</a></div>
        </li></ul></div>
  <div class="CollapsiblePanelContent"><p>The jGE NetLogo v2.0 is a jGE (Java Grammatical Evolution) library
extension for NetLogo 4.1. The jGE library
(<a
href="http://www.bangor.ac.uk/~eep201/jge">http://www.bangor.ac.uk/~eep201/jge</a>)
was the first implementation of Grammatical Evolution in Java.

<p>The goal of this extension is to allow both NetLogo users to get familiar with
and use Grammatical Evolution within their models, and people interested in
Evolutionary Computation to use Evolutionary Algorithms (like Grammatical
Evolution) directly within a modelling environment like NetLogo for the
evolution of the morphology and behaviour of agents.

<p>Just unzip the following archive to the extensions folder and you can use the
Grammatical Evolution algorithm in your NetLogo models.

<p>The zip archive includes also:
<ul class="PanelContentList"><li>The Documentation and Manual.</li>
<li>The source code of the extension.</li>
<li>A Demonstration model of how to use the jGE NetLogo extension.</li>
<li>The jGE Library.</li>
<li>Some demo BNF grammars.</li>
</ul>

[download](4.1/extensions/jge.zip)



</div>
</div>



<ul>
  
## for NetLogo 4.0      

see this [separate page](http://ccl.northwestern.edu/extensions_40.shtml)

Note that 4.0 extensions don't work with 4.1 or 5.0 (unless they are recompiled).
