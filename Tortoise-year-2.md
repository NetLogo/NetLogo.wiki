(“beak” refers to the web-based UI shared by Tortoise and Teletortoise)

in progress:

 * refactoring compiler front end, cutting dependencies on JVM engine (Seth)
 * clean up headless.lang testing infrastructure (Seth)
 * evaluate Scala-JS (Jason, Seth)
 * cleanup/consolidation and stability of “beak” (Bryan)

then:

 * hook Tortoise up to headless.lang testing infrastructure (Seth, Jason)

and then:

 * add breeds to compiler and engine code
 * do whatever is else (besides breed support) needed to get Climate Change running

and ongoing stuff:

* improve or replace existing CoffeeScript engine code (?)
* evaluate TypeScript (Bryan)
* further “beak” improvements (Bryan)
* continue evaluating sbt 0.13 (Seth)
* continue evaluating Nashorn (Seth)

done:

* July 2013
    * √ merge latest headless branch code onto tortoise branch (Seth)
    * √ make T/TT web app work with latest code on headless branch (Jason, Seth)
* earlier
    * √ syntax highlighting code editor (Jason)
    * √ edit Code tab in-browser (Bryan)
    * √ all Models Library models available in Teletortoise (Bryan)
    * √ all turtle shapes now supported (Bryan)
    * √ substantial progress on compiler front end refactoring (Seth)
    * √ assorted devel infrastructure stuff (Seth):
        * √ branch Tortoise off headless not master (many fewer distractions there)
        * √ move to Java 7
        * √ drop PicoContainer

for even earlier history, see [[Tortoise year 1]]