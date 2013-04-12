This report is dated April 2013. It is unofficial.

For background on the InquirySpace project as a whole, see http://concord.org/projects/inquiryspace.  This report covers the activities of project personnel at Northwestern University.

## Background

The Northwestern team's development efforts are focused on producing a version of NetLogo that will backwards-compatibly run existing NetLogo models in-browser on a JavaScript + HTML5 base.

This new version will replace the NetLogo applet, which was our old way of running simulations in the browser.  Applets don't work on mobile devices and are a dying technology even on the desktop, due to security problems, slow load times, and other issues.  They are no longer suitable for use in schools.

By contrast, JavaScript and HTML5 are secure, nearly universally available, and (in the latest browsers) fast enough to compete with the JVM.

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

We have built several prototype systems to evaluate technology choices
and explore possible designs and architectures. [...]