This report is dated April 2013. It is unofficial.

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

We may eventually replace Rhino with [Nashorn (http://openjdk.java.net/projects/nashorn/).  Nashorn is new and fast-evolving; it should be much faster than Rhino and support newer versions of JavaScript.

## Prototype-building

We have built several prototype systems to evaluate technology choices and explore possible designs and architectures.

The first prototype of what would eventually become Teletortoise (see below) was [Wolf](https://github.com/SethTisue/Wolf). It used the Play framework and WebSockets to run a headless NetLogo instance on the server, accept commands from a browser-based command center, and display the results by rendering PNG images on the server. No actual code from Wolf survived into later versions, but the project helped cement our confidence in Play and WebSockets.

Wolf's successor was a [NetLogo web app](https://github.com/NetLogo/NetLogo/wiki/Web-Interface) built using Node.js and Play. We never planned to keep Node.js in the long run, but using it temporarily allowed our intern to work entirely in JavaScript for both client and server code, without having to learn Scala. This app had a richer user interface than Wolf, and rather than using PNG images, it rendered simulation state using JSON updates. Some of the code has survived for reuse in Tortoise and Teletortoise.

Bryan Head re-implemented some well-known NetLogo models directly in CoffeeScript, in a prototype project he called [WebLogo](https://bitbucket.org/qiemem/weblogo). This was our first experience with CoffeeScript and we found that we liked the language and that the performance was surprisingly good.

Although we didn't build it ourselves, we've been closely monitoring Redfish Group's [AgentScript](https://github.com/backspaces/agentscript) project, which (like WebLogo) involves writing NetLogo-like models in CoffeeScript. We expect to learn a lot from their experiences and possibly share code in the future.

To pilot integration of NetLogo with Data Games, we built a JSON data exporter for BehaviorSpace that output NetLogo parameter-sweeping experiment results in a format that was readable by Data Games to visualize and explore the data in both graph and table form. This worked well and will serve as a basis for future, closer integration between NetLogo and Data Games.

Although we aim to jettison applets in the long run, for prototyping we continue to support the applet version of NetLogo, which with our assistance was integrated by Concord Consortium into the InquirySpace environment as a prototype of the eventual overall system. In this applet-based prototype, data from a running NetLogo simulation is displayed live in both graph and table form in Data Games.


