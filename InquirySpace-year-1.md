(This report is dated April 2013. It is unofficial. It will not be updated after April 2013; other pages in the wiki may have more current information.)

For background on the InquirySpace project as a whole, see http://concord.org/projects/inquiryspace.  This report covers the activities of project personnel at Northwestern University.

## Background

The Northwestern team's development efforts are focused on producing a version of NetLogo that will backwards-compatibly run existing NetLogo models in-browser on a JavaScript + HTML5 base.

This new version will replace the NetLogo applet, which was our old way of running simulations in the browser.  Applets don't work on mobile devices and are a dying technology even on the desktop, due to security problems, slow load times, and other issues.  They are no longer suitable for use in schools.

By contrast, JavaScript and HTML5 are secure, nearly universally available, and (in the latest browsers) fast enough to compete with the JVM.

Our top priorities for this work are:

 * backwards compatibility with the existing NetLogo language and existing NetLogo models
 * integration with the InquirySpace environment

## Development team

Uri Wilensky is overseeing the Northwestern team and directing the design.  Seth Tisue is the technical lead and is doing the main work on the new compiler, with some open-source assistance from Josh Cough. Jason Bertsche is building the browser front end, based on an initial prototype by Philip Woods.  Bryan Head is writing the Canvas-based renderer and the CoffeeScript agent engine code.  Nicolas Payette is responsible for the event-sourcing code in server-side NetLogo.  Our main liaison at Concord Consortium is Stephen Bannasch.

## Technology selection

We used the initial months of the first project year to evaluate and select technologies.

Like NetLogo (since 2011), our new work is open source software, under the same license, the GNU GPL (GNU General Public License).  Source code and project documents are in public repositories hosted on GitHub.  Development work is discussed in the open on a public mailing list, netlogo-devel, hosted on Google Groups.

Although the new system is JavaScript-based, we are not abandoning the JVM-based NetLogo, which will continue to exist both on the desktop and server-side.  Server-side code will support the browser-based system.  Nearly all of our JVM-based work is now done in Scala, not Java.  Scala compiles to JVM byte code.  We upgraded this year to JVM version 6 and Scala version 2.10.  Our build system is the Scala-based SBT 0.12.  (This year we completed our transition from Make to SBT.) We run continuous-integration tests on a Jenkins server hosted at Northwestern.

For targeting JavaScript, our programming language of choice is CoffeeScript.  We researched other so-called "alt-JS" languages that compile to JavaScript, especially hoping for a statically typed alternative, but nothing seemed both lightweight and mature enough to bet on.  (Alternatives we researched included Fay, Roy, Elm, Typescript, ASM.js, and ClojureScript.)  SBT easily incorporates CoffeeScript code into our projects via the coffeescripted-sbt plugin.

Our web framework of choice for server-based applications is Play 2. We're using WebSockets for client/server communication; not every browser in the field currently, supports them but we expect that will change soon. Using WebSockets has somewhat restricted our choice of virtual server hosting; we tried Heroku and dotCloud but they don't currently offer WebSockets and the workarounds they offer are cumbersome.  Currently we are  hosting our web apps on Linode.

For 2D rendering in-browser we are using Canvas.  We have conducted some performance experiments with SVG+D3 instead, but with disappointing results; still, this is a decision we may revisit in the second project year.

We are targeting modern browsers only, on the assumption that in just a couple years today's cutting edge browsers will be in widespread use.

For testing purposes during development, we're using [Rhino](https://developer.mozilla.org/en-US/docs/Rhino) to run JavaScript code on the JVM. Once our automated tests pass on Rhino, we manually test in the browser using Firefox, Chrome, and Safari. (We don't yet have any automated browser-based testing.)

We may eventually replace Rhino with [Nashorn](http://openjdk.java.net/projects/nashorn/).  Nashorn is new and fast-evolving; it should be much faster than Rhino and support newer versions of JavaScript.

## Prototype-building

We have built several prototype systems to evaluate technology choices and explore possible designs and architectures.

The first prototype of what would eventually become Teletortoise (see below) was [Wolf](https://github.com/SethTisue/Wolf). It used the Play framework and WebSockets to run a headless NetLogo instance on the server, accept commands from a browser-based command center, and display the results by rendering PNG images on the server. No actual code from Wolf survived into later versions, but the project helped cement our confidence in Play and WebSockets.

Wolf's successor was a [NetLogo web app](https://github.com/NetLogo/NetLogo/wiki/Web-Interface) built using Node.js and Play. We never planned to keep Node.js in the long run, but using it temporarily allowed our intern to work entirely in JavaScript for both client and server code, without having to learn Scala. This app had a richer user interface than Wolf, and rather than using PNG images, it rendered simulation state using JSON updates. Some of the code has survived for reuse in Tortoise and Teletortoise.

Bryan Head re-implemented some well-known NetLogo models directly in CoffeeScript, in a prototype project he called [WebLogo](https://bitbucket.org/qiemem/weblogo). This was our first experience with CoffeeScript and we found that we liked the language and that the performance was surprisingly good.

Although we didn't build it ourselves, we've been closely monitoring Redfish Group's [AgentScript](https://github.com/backspaces/agentscript) project, which (like WebLogo) involves writing NetLogo-like models in CoffeeScript. We expect to learn a lot from their experiences and possibly share code in the future.

To pilot integration of NetLogo with Data Games, we built a JSON data exporter for BehaviorSpace that output NetLogo parameter-sweeping experiment results in a format that was readable by Data Games to visualize and explore the data in both graph and table form. This worked well and will serve as a basis for future, closer integration between NetLogo and Data Games.

Although we aim to jettison applets in the long run, for prototyping we continue to support the applet version of NetLogo, which with our assistance was integrated by Concord Consortium into the InquirySpace environment as a prototype of the eventual overall system. In this applet-based prototype, data from a running NetLogo simulation is displayed live in both graph and table form in Data Games.

## Tortoise and Teletortoise

We are simultaneously pursuing two approaches for running NetLogo simulations in the browser.  Our code names for these two approaches while they are still under development are “Tortoise” and “Teletortoise”.

Tortoise is the all-JavaScript, entirely client-side system described above, in which the simulation runs entirely in the browser, using JavaScript for computation and HTML5 for display.

Teletortoise is a hybrid client/server system where the simulation runs on the server using the JVM version of NetLogo, using the browser only to render the results (including live animation of simulation progress).

|               | Tortoise      | Teletortoise |
| -------------:|:-------------:|:------------:|
| **compiler**  | server        |   server     |
| **engine**    | browser       |   server     |
| **graphics**  | browser       |   browser    |

Our main goal on this grant is to build Tortoise, but Teletortoise is important as well. There are pros and cons to both approaches:

 * Tortoise requires little or no server-based support and is not limited by bandwidth.
 * On the other hand, Teletortoise supports the full feature set of JVM-based NetLogo now, features that will take years to duplicate in Tortoise. It also supports existing JVM-based extensions.
 * Teletortoise will serve as the basis for our next-generation HubNet technology for participatory simulations.

Tortoise is a single-user system, since the simulation is running in the user's own browser, but Teletortoise is a multi-user system, where any number of participants can observer and control the same model run together and discuss it in the integrated chat room.

## Event-sourcing

Tortoise and Teletortoise are not entirely separate projects. Much of the code will be shared in common. In particular, most of the JavaScript+HTML5 code for the user interface in the browser is the same in both.

This is possible because both Tortoise and the JVM-based NetLogo have an “event-sourced” architecture, where running a simulation generates a stream of state-change events, which can then be received and rendered separately. In Tortoise, the events are both generated and handled by the browser. In Teletortoise, the events come from the server.

Since server-side NetLogo and Tortoise both generate the same events, the same browser front end can
be used for display and interaction with either back end. Regardless of where the events are coming from, they can be handled uniformly.

Events can also be recorded and replayed later, so this architecture can be used to play back previously recorded model runs. Event types include agent state changes, drawing events (pen marks and stamps), and plotting events. (This year, we substantially rewrote NetLogo's plotting and drawing subsystems so they generate these new events.)

This event-sourced architecture was originally developed for [[model runs]] recording and replay for our ModelSim grant, but we had in mind all along that we would also use it for Tortoise, Teletortoise, and HubNet.

## Tortoise compiler

 * January 28, 2013: more prims `sprout`, `<=`, `>=`
 * January 27, 2013: more prims `setxy`, `random-xcor`, `random-ycor`
 * January 27, 2013: more prims: `and`, `or`, `self`, `with`
 * January 25, 2013: `left`, `right`, `back`
 * January 24, 2013: global variables, random numbers
 * January 21–23, 2013: beefing up engine side (turtle birth death & motion, patches, `ask`)
 * January 20, 2013: support for `let`, `while`, `if`, `ifelse`, procedure calls
 * January 16, 2013: compiled commands can generate output
 * January 16, 2013: compiler handles NetLogo commands
 * January 16, 2013: compiler handles NetLogo arithmetic expressions (+, -, *, /)
 * January 15, 2013: compiler handles NetLogo literals (numbers, strings, booleans, and lists)

Write a compiler that takes NetLogo code as input and outputs JavaScript
code (perhaps via CoffeeScript as an intermediary).  The resulting code
will make calls to the ENGINE.

The compiler itself can be written in Scala and run server-side.  That
way we can use already-implemented early compiler phases such as the
lexer and parser.  In principle, only the back end needs to be
different.  (In practice, the existing front end will need some
refactoring in order to support the needs of two different back ends.)

The very primitive initial version handles literals (numbers, strings,
booleans, lists), arithmetic operators (+, -, *, /), and the
output-print command.  Plus it has silly fake implementations (in
CoffeeScript) of clear-all, cro, count, turtles.  I say silly/fake
because they don't use actual turtles yet, they just update or query a
global turtle count; I just wanted to get some CoffeeScript code in the
loop (using Doug Tangren's coffeescripted-sbt plugin).

The tests in `CompilerTests` verify that the compiler produces the
expected JavaScript output.

The tests in `TestTortoise` actually run the generated JavaScript
using Rhino, run the original code in NetLogo, and verify that the
results are the same both ways.

 * compiler front end (server-side, Scala)

The Tortoise compiler is written in Scala 2.10 and reuses the early phases of the existing NetLogo compiler. This year we substantially reworked several major components of the compiler in order to make them usable by Tortoise, most significantly, a full rewrite of the first phase of the NetLogo parser. The various phases of compilation were refactored and divided into a “front end” and “back end”, with the front end consisting of only the phases used by Tortoise.

For now the compiler generates JavaScript directly. Later, we may change to generating CoffeeScript instead, then compiling that to JavaScript. For now, generating JavaScript directly simplifies our development process.

Since the compiler only runs on the JVM, compilation can't happen in the browser. It must happen ahead of time, or if the on-the-fly compilation is needed, it must happen server-side. (In the long run, it might become possible to compile Scala to JavaScript, in which case compilation could happen in the browser again. And/or, we might also eventually build a desktop app that bundles a JavaScript-based client with a JVM-based “server” that actually runs locally behind the scenes.)

Supported language features

full NetLogo syntax
procedure definitions
ask, while, if, ifelse, repeat
set, let
globals, turtles-own, patches-own
agentsets (limited)


More primitives
clear-all
+ – * / = != < > <= >=
and or
fd lt rt setxy die
crt cro sprout
self
with
Supported models
Termites
Life
(both with some changes)

## Other Tortoise components

Besides the compiler and the user interface, the other remaining major components of Tortoise are the event coalescer, the engine, and the renderer. The engine represents turtles, patches, links, agentsets, and other NetLogo entities as data structures which are access and manipulated by the JavaScript code generated by the compiler. This code handles things like agent locations and movement, distances and angles, agent variables, agent creation and destruction, agentset operations, world topologies, and so forth.

So far we have only replicated a small part of NetLogo's agent engine in CoffeeScript. A major challenge for next year will be to greatly expand this subset without doubling our overall development, maintenance, and testing effort. We are investigating technologies that may be able to assist with, such as automated translation of Scala code to JavaScript.

 * update coalescer (CoffeeScript)
 * 2D renderer (CoffeeScript)

## Testing

testing: investigated Nashorn (Java 8), but it isn't ready yet.  so
we use Rhino (Java 6/7) to run the JavaScript output of the compiler
on the JVM using an identical RNG, then also run the original
NetLogo code in regular NetLogo, and we compare the results to make
sure they are identical

## Bringing it all together

Our main goal this year was to build a complete, working system as soon as possible, end to end, with a rough minimal version of every component in place, and a basic suite of automated tests passing. We successfully achieved this goal, with the first version of Tortoise going online in February, and initial integration of Teletortoise with the InquirySpace environment achieved shortly thereafter.

The models we have working so far in Tortoise are Life and Termites.  (We plan to tackle Climate Change and Wolf-Sheep Predation next, but to implement these, we'll need to support turtle breeds. Turtle breeds are just one of many NetLogo language features that the compiler doesn't support yet.)

Even without any significant performance tuning work having been done, Tortoise is already only about 10x-15x slower than the JVM NetLogo. We expect to close much of that gap in year two. (Note this figure is engine performance only; we haven't benchmarked graphics rendering performance yet.)

This first version of Tortoise works on both desktop browsers and iOS-based mobile devices (iPhones and iPads). It doesn't currently work on Android devices, but we plan to address that in year two.

## Run them yourself online

 * Tortoise: https://github.com/NetLogo/NetLogo/wiki/Tortoise
 * Teletortoise: https://github.com/NetLogo/Teletortoise/wiki

Just look for the big green "Go" buttons on both pages.

## Screen shots

 * Teletortoise: ![Teletortoise](http://f.cl.ly/items/3p2S2C2C2v383u1J2z2z/Teletortoise2.png)
 * Tortoise: ![Tortoise](http://f.cl.ly/items/1I0r173d333c2a3D2w2u/Screen%20Shot%202013-04-11%20at%209.12.54%20PM.png)
 * NetLogo JVM applet embedded in InquirySpace: ![applet](http://f.cl.ly/items/223p2D0o313K2q0r3k2J/embedded-applet.png)
 * Teletortoise embedded in InquirySpace: ![embedded](http://f.cl.ly/items/0Y3P2A0A0b2H0T0z0f44/inquiryspace-embedded.png)
