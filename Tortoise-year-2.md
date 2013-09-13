(“beak” refers to the web-based UI shared by [[Tortoise]] and Teletortoise)

in progress (features):

 * get Climate Change running:
   * first by working around missing features:
     * prepare a version of the model that needs fewer features (Seth)
     * add any missing prims needed to make it run (Seth)
     * get it running in-browser (all)
   * then adding those features back:
     * add tick counter back in (Frank)
     * add breeds back in (Frank)
     * add vertical cylinder and `can-move?` back in
     * add scale-color back in
     * anything else to add back in?
     * sliders, plots, monitors?

in progress (infrastructure):

 * evaluate Scala-JS (Jason) (ongoing since August 2013)
 * hook Tortoise up to headless.lang testing infrastructure (Seth, Jason) (ongoing since July 2013)
 * refactoring compiler front end, cutting dependencies on JVM engine (Seth) (ongoing since late 2012)
 * cleanup/consolidation and stability of “beak” (Bryan) (ongoing since early 2013?)

other ongoing stuff:

* improve or replace existing CoffeeScript engine code (Frank, Jason)
* evaluate TypeScript (Bryan)
* further “beak” improvements (Bryan)
* continue evaluating Nashorn (Seth) (some work done; on hold for now)
* ongoing testing of Scala 2.11 (Seth) (sporadic, ongoing)

done:

* September 2013
    * √ restructuring of compiler packages (Seth)
    * √ clean up headless.lang testing infrastructure (Seth)
* August 2013
    * √ Frank Duncan hire (all)
    * √ get CI builds going on Travis (Seth)
    * √ move to sbt 0.13 (Seth)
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