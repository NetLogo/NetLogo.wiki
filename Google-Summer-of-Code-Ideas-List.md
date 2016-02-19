# Welcome

**To jump directly to the proposals, click [here](https://github.com/NetLogo/NetLogo/wiki/Google-Summer-of-Code-Ideas-List#project-proposals).**

# Why choose us?

This might interest you if you want to:
 * make things for __kids__, __teachers__, and __scientists__
 * work with __researchers__ at a university
 * write __Scala__ and __CoffeeScript__
 * hack on __compilers__ and __interpreters__
 * do __functional programming__
 * build a __web application__
 * use the __Play__ web framework
 * do your work on __GitHub__ (https://github.com/NetLogo)

# What is NetLogo?

![banner](https://upload.wikimedia.org/wikipedia/en/4/43/Netlogo.png)

NetLogo is a programming language for kids, teachers, and scientists to build simulations and games. Anyone can use it to learn how to program. Teachers use NetLogo simulations to teach science, math, social studies, and other subjects. Researchers in many fields build simulations and study their behavior.

Traditional dialects of Logo only have one turtle, or a few.  NetLogo lets you make thousands of turtles and use them to represent people, animals, particles, or anything you can imagine. Turtles can move, grow, interact, reproduce, and die. The NetLogo world also includes patches (the grid cells turtles move over) and links (which connect turtles to each other).

NetLogo grew out of the earlier StarLogo language, which came out of the MIT Media Lab. NetLogo began in 1999 and has been open-source software since 2011, under a GPL license. NetLogo was created by [Uri Wilensky](http://ccl.northwestern.edu/uri/). Development is based at Northwestern University. Most of our funding comes from the National Science Foundation.

For more information, visit:

 * home page: http://ccl.northwestern.edu/netlogo/
 * Wikipedia article: https://en.wikipedia.org/wiki/NetLogo
 * development headquarters: https://github.com/NetLogo/NetLogo
 * questions on Stack Overflow: http://stackoverflow.com/questions/tagged/netlogo

# What does it look like?

NetLogo code looks like this:

![code](http://cl.ly/image/3X1c0b222V1Y/Screen%20Shot%202014-02-14%20at%201.49.57%20PM.png)

Running that code produces this:

![DLA Simple](http://cl.ly/image/3M3A3b341v2E/DLA%20Simple%20view.png)

Here are some other models from our [Models Library](http://ccl.northwestern.edu/netlogo/models) of hundreds of examples:

![models](http://ccl.northwestern.edu/netlogo/docs/images/thumbnails.png)

# What is NetLogo Web?

[NetLogo Web](http://www.netlogoweb.org/launch) is our new, browser-based implementation of NetLogo.

The original, mature NetLogo implementation is written in Scala and Java and runs on the JVM (Java Virtual Machine), with a Swing-based user interface. Simulations created in the desktop application can be saved as Java applets to run in a browser.

NetLogo Web is our effort to reimplement NetLogo on a HTML5/JavaScript base. It will backwards-compatibly run existing NetLogo models in-browser and replaces applets, which are a dead technology. By contrast, JavaScript and HTML5 are secure and nearly universally available.

Working on NetLogo Web involves the following languages:

 * The NetLogo Web simulation engine is in CoffeeScript.
 * The NetLogo Web compiler is in Scala and produces JavaScript code.  We use ScalaJS to produce a JavaScript version of the NetLogo compiler, which then runs in the browser along the CoffeeScript-based simulation engine.
 * The NetLogo Web web app server-side is in Scala, using the Play framework.
   * This is only part of the truth, and only applies to NetLogo Web development.  The NetLogo Web site is actually just static HTML files scraped from a Play application.
 * The NetLogo Web browser client uses CoffeeScript, HTML5, and CSS.

More information on NetLogo Web (development status, architecture, source code, build instructions, etc) is here:

 * https://github.com/NetLogo/NetLogo/wiki/NetLogo%20Web

# Project proposals

For all projects, the main mentor will be [Jason](https://github.com/TheBizzle), with support by [Robert](https://github.com/mrerrormessage/) and [Bryan](https://github.com/qiemem/).

## NetLogo: Better IDE

**Brief explanation**:

NetLogo (the JVM-based desktop application) has often been criticized for its rudimentary IDE.  Many users wish to be able to work on NetLogo code with the types of features that you would expect to find in a fully-featured IDE (like Eclipse for Java).  However, the NetLogo IDE is a ways off from that.  This project would involve basically adding functionality of your choice to NetLogo's code editor.

**Expected results**:

Better IDE-like capabilities in desktop NetLogo (e.g. "find usages", "refactor code to function", a Vim editor mode, etc.)

**Knowledge prerequisite**:

  * Java
  * Scala
  * Swing

**Skill level**:

Medium

## NetLogo Web: Better IDE

**Brief explanation**:

All the same criticisms (and then some) that apply to desktop NetLogo's IDE (in the project listed above) also apply to NetLogo Web's IDE.  This project would essentially involve adding functionality of your choice to NetLogo Web's code editor.

**Expected results**:

Better IDE-like capabilities in NetLogo Web (e.g. "find usages", "refactor code to function", a Vim editor mode, etc.)

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)
  * HTML
  * CSS

**Skill level**:

Medium

## NetLogo Web: External File Interactions

**Brief explanation**:

The desktop version of NetLogo has various things that require reading data from the disk in order to affect a simulation.  For example, you might want to load up an image to display as a backdrop for your model.  Or you might want your model to write out a file with some data about the simulation.  You might even want to read in, say, a configuration of a simulated network.  What all of these things have in common is interacting with the file system in order to influence the model.

However, in NetLogo Web, where things are happening in the browser, there's a lot less freedom for a program to do those sorts of things.  There are already many models making use of this sort of functionality, so one approach to implementing this in NetLogo Web might be to emulate a file system in the browser, to keep the models working like they did in desktop NetLogo.  Another approach would be to forget about file systems, and implement new primitives that leverage the full power of the modern web and just operate on URLs.  The task could be approached in either way.

**Expected results**:

Working language primitives for interacting with data outside of NetLogo Web (e.g. reading files, writing files, reading files or images from URLs, saving files to a service like Dropbox or Google Drive, etc.)

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Medium

## NetLogo Web: Engine Performance

**Brief explanation**:

Simulation engines need to be fast, and NetLogo Web is no exception in that regard  The standard, JVM-based version of NetLogo is fast, but NetLogo Web isn't nearly as fast as it could be.  A wide variety of the NetLogo Web engine's different bits of functionality need to be improved to run faster.

**Expected results**:

A faster NetLogo Web engine.

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Medium-High

## NetLogo Web: Performance of Code Generated by Compiler

**Brief explanation**:

Just as the simulation engine needs to be fast, the code generated by the compiler also needs to be fast.  Since NetLogo Web would benefit greatly from performance improvements, and does almost no compiler optimization, this is a huge area for potential speedups.

**Expected results**:

Faster code being generated by the NetLogo Web compiler.

**Knowledge prerequisite**:

  * Scala
  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Medium

## NetLogo Web: State Import/Export

**Brief explanation**:

It's not unusual in the NetLogo community for someone to find the state of their model interesting and worthy of sharing with other NetLogo users.  In desktop NetLogo, this is made possible with the `export-world` and `import-world` language primitives.  However, NetLogo Web does not yet support those primitives.

It would be very valuable to us to implement those primitives.  On top of this enabling a major feature in NetLogo Web, being able to save and reapply model states would be useful for other purposes, as well (e.g. testing, infrastructure).

**Expected results**:

  1. Essential: The ability to serialize the state of a NetLogo simulation in NetLogo Web
  2. Nice to have: The ability to read in a serialized model
  3. Stretch goal: The ability to read in the XML `export-world`s from desktop NetLogo
  4. Super stretch goal: The ability to produce XML `export-world`s like those from desktop NetLogo

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Easy-Medium

## NetLogo Web: authoring

**Brief explanation**:

Currently, NetLogo Web doesn't have much support for people to **create** models.  Instead, most efforts thus far have gone into allowing users to **view**, **run**, and **use** existing models.  At some point, we will need to support **authoring** models in NetLogo Web—that is, allowing people to build user interfaces in the browser and write NetLogo code in the browser in a powerful IDE-like environment.

**Expected results**:

Some browser-based authoring tools for NetLogo Web (e.g. WYSIWYG interface editor, IDE tools).

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)
  * HTML
  * CSS

**Skill level**:

Medium 

## NetLogo Web: UI redesign

**Brief explanation**:

The old, desktop-based version of NetLogo has a crusty old user interface.  We would like for NetLogo Web to bring NetLogo into the 21st Century with a sleek, pleasant-to-use user interface that utilizes good aspects of modern GUI design.  We could use help in designing and implementing an improved GUI.

**Expected results**:

An overhauled, fresh, new, browser-based user interface for NetLogo Web.

**Knowledge prerequisite**:

  * HTML
  * CSS
  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Medium-High

# Questions?

If you have questions, input, or ideas of your own to propose, please send them to the [netlogo-devel](https://groups.google.com/forum/#!forum/netlogo-devel) group.