![banner](https://upload.wikimedia.org/wikipedia/en/4/43/Netlogo.png)

# What is NetLogo?

NetLogo is a programming language for kids, teachers, and scientists to build simulations and games.

Traditional dialects of Logo only have one turtle, or a few.  NetLogo lets you make thousands of turtles and use them to represent people, animals, particles, or anything you can imagine. Turtles can move, grow, interact, reproduce, and die. The NetLogo world also includes patches (the grid cells turtles move over) and links (which connect turtles to each other).

NetLogo grew out of the earlier StarLogo language, which came out of the MIT Media Lab. NetLogo began in 1999 and has been open-source software, based at Northwestern University, since 2011.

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

Here are some other models from our Models Library of hundreds of examples:

![models](http://ccl.northwestern.edu/netlogo/docs/images/thumbnails.png)

# What is Tortoise?

Tortoise is our code name for our new, browser-based implementation of NetLogo.

The original NetLogo implementation is written in Scala and Java and runs on the JVM (Java Virtual Machine), with a Swing-based user interface. Simulations created in the desktop application can be saved as Java applets to run in a browser.

Tortoise is our code name for our effort to reimplement NetLogo on a HTML5/JavaScript base. Tortoise will backwards-compatibly run existing NetLogo models in-browser. Tortoise replaces applets, which are a dead technology. By contrast, JavaScript and HTML5 are secure, nearly universally available, and (in the latest browsers) fast enough to compete with the JVM.

# Project proposals

  * Tortoise: plotting
  * Tortoise: drawing layer
  * Tortoise: performance

More coming soon.

# Questions?

If you have questions, input, or ideas of your own to propose, please send them to [netlogo-devel](https://groups.google.com/forum/#!forum/netlogo-devel).