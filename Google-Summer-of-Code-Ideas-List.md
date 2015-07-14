(Our 2014 application to be a mentoring organization wasn't accepted. The feedback we received was that we need more detailed description of the ideas. We hope to try again another year. In the meantime, the project ideas below could be tackled by any interested open-source developer.)

# Welcome

Welcome Google of Summer of Code applicants! We invite you to apply to work with us.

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

(if you already know, then scroll down for the actual project ideas)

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

NetLogo Web is our code name for our new, browser-based implementation of NetLogo.

The original, mature NetLogo implementation is written in Scala and Java and runs on the JVM (Java Virtual Machine), with a Swing-based user interface. Simulations created in the desktop application can be saved as Java applets to run in a browser.

NetLogo Web is our effort to reimplement NetLogo on a HTML5/JavaScript base. It will backwards-compatibly run existing NetLogo models in-browser and replaces applets, which are a dead technology. By contrast, JavaScript and HTML5 are secure, nearly universally available, and (in the latest browsers) fast enough to compete with the JVM.

Working on NetLogo Web involves the following languages:

 * The NetLogo Web compiler is in Scala. It compiles NetLogo code to JavaScript.
 * The NetLogo Web simulation engine is in CoffeeScript.
 * The NetLogo Web web app server-side is in Scala, using the Play framework.
 * The NetLogo Web web app client UI uses CoffeeScript, HTML5, and CSS.

We are also considering alternatives to CoffeeScript such as Dart, TypeScript, and Scala.js.

NetLogo Web is a work in progress, but here are examples we already have working:

 * [Climate Change simulation](http://www.google.com/url?q=http%3A%2F%2Fccl.northwestern.edu%2Fdevel%2FClimateChange%2Fclimatechange.html&sa=D&sntz=1&usg=AFQjCNHbZ9lWSatFv6p6VOwECRzl9QkOcg)
 * [more simulations](http://ccl.northwestern.edu/tortoise/2013-10-25/)
  * biology: Ants, Slime, Termites, Wolf Sheep Predation
  * chemistry and physics: B-Z Reaction, Boiling, Rope, Sandpile
  * earth science: Climate Change, Fire
  * social science: Voting
  * computer science: Life, Vants

More information on NetLogo Web (development status, architecture, source code, build instructions, etc) is here:

 * https://github.com/NetLogo/NetLogo/wiki/NetLogo%20Web

# Project proposals

For all projects, the main mentor will be [Jason](https://github.com/TheBizzle), with support by [Frank](https://github.com/frankduncan/) and [Bryan](https://github.com/qiemem/).

## NetLogo Web: drawing layer

**Brief explanation**:

Standard NetLogo has a concept of a "drawing layer" where certain things:

 * trails drawn by a turtle's pen
 * “stamped” turtle and link shapes
 * bitmapped images loaded from disk

are drawn.  We need to add that to the canvas-based view for NetLogo Web.

The new code should also be able to listen for drawing layer events coming from JVM NetLogo, too.

**Expected results**:

Canvas-based support for a separate graphical layer of the NetLogo Web view where anything can be drawn.

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Easy-Medium

## NetLogo Web: performance

**Brief explanation**:

Simulation engines need to be fast, and NetLogo Web is no exception here!  The standard, JVM-based version of NetLogo is fast, but NetLogo Web isn't nearly as fast as it could be.  A wide variety of the NetLogo Web engine's different bits of functionality need to be improved to run faster.

**Expected results**:

A faster NetLogo Web engine.

**Knowledge prerequisite**:

  * JavaScript or another common compile-to-JavaScript language (e.g. CoffeeScript)

**Skill level**:

Medium-High

## NetLogo: better IDE

**Brief explanation**:

NetLogo (the JVM-based desktop application) has often been criticized for its rudimentary IDE.  Many users wish to be able to work on NetLogo code with the types of features that you would expect to find in a fully-featured IDE (like Eclipse).  However, the NetLogo IDE is quite a ways off from that (though, there is some existing infrastructure for this sort of thing).  This project would involve basically having free reign over the "Code" tab and adding whatever functionality interests you to the IDE capabilities of NetLogo.

**Expected results**:

Better IDE-like capabilities (e.g. "find usages", "refactor to function", a Vim editor mode, etc.)

**Knowledge prerequisite**:

  * Java
  * Scala
  * Swing

**Skill level**:

Medium 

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

## NetLogo Web: UI reimplementation

**Brief explanation**:

The old, desktop-based version of NetLogo has a crusty old user interface.  We would like for NetLogo Web to bring NetLogo into the 21st Century with a sleek, pleasant-to-use user interface that picks and chooses from the tasteful and the tasteless of modern GUI design.  We will suggest a (re-)designed GUI, and you will be free to help in refining that design and in spearheading the initiative to implement it.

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