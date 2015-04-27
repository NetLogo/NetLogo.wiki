Basically, no one on the NetLogo development team uses Eclipse, so these instructions haven't been updated since 2013.  As such, they are expected to be outdated and currently considered obsolete.  Updates to the instructions are definitely welcome, though.

If you have questions regarding the use of NetLogo with Eclipse, please direct them to the [netlogo-devel](https://groups.google.com/forum/#!forum/netlogo-devel) group and, hopefully, discussions that happen there will serve as a basis for updating this page. Or if you have anything that you would like to add directly to this this page, then by all means, please do!

# Getting Eclipse and the Scala IDE

The following is the setup used at the CCL by Nicolas Payette, as of December 2012. Other combinations of platforms/versions may work just as well, but have not been tested.

I currently use the "Eclipse IDE for Java Developers" package of Eclipse Indigo (3.7.2) under Ubuntu 12.04 64 bits, available here:

http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/indigosr2

The Scala plugin for Eclipse is marketed as the [Scala IDE](http://scala-ide.org/). It gathered somewhat of a bad reputation in its early days because it was fairly unstable, but those days are now far behind and it has become a very reliable and pleasant tool to use, especially since it's development has been brought under the [TypeSafe](http://typesafe.com/) umbrella.

The 2.1 branch has lots of nice features compared to the 2.0.x branch and is well worth going for. Implicit highlighting, in particular, is a game changer. I have been using the [nightlies](http://scala-ide.org/download/nightly.html) without problems for a while, but if you want to be on the safe side, you should get the milestone builds:

http://scala-ide.org/download/milestone.html

(Be sure to get the build for your version of Eclipse and **Scala 2.9.x**, as NetLogo currently uses Scala 2.9.2.)

# Generating an Eclipse project

The Eclipse project files (namely `.project` and `.classpath`) are not under version control. (Maybe they should be?)

They are, however, fairly easy to generate for a given project if you use the [sbteclipse](https://github.com/typesafehub/sbteclipse#readme) sbt plugin. See the [instructions for installing sbteclipse](https://github.com/typesafehub/sbteclipse/wiki/Installing-sbteclipse). I recommend you install the plugin globally, by editing your `~/.sbt/plugins/plugins.sbt`, so it will always be available when you use sbt.

The procedure for generating the NetLogo project files is different depending on the version of NetLogo that you want to build, because NetLogo got split into two different sbt projects on the 6.x branch (a "main" project, and a "headless" subproject, or however we end up naming it). The 5.x branch was one big project. We'll start with that.

The following instructions will assumed that you have already cloned a NetLogo branch and that you have the sbt build working. See [[Building]] if that is not yet the case.

## For the 5.x branch

Go to your main repo directory and ask sbt to run the `eclipse` command:

`./sbt eclipse`

This will generate both the Eclipse `.project` and `.classpath` files based on the sbt definition of the NetLogo project. Next, go into Eclipse and choose **File / Import... / General / Existing Projects Into Workspace**. Choose your main repo directory as the projects root directory. Eclipse should find the project files and import NetLogo as a perfectly working Eclipse project.

You may get a few "The serializable class  does not declare a static final serialVersionUID field of type long" warnings, but you can disable those in the **Java Compiler** section of your Eclipse project properties if they bother you.

That's all there is to it.

## For the 6.x branch


***
**WARNING: we just updated the `6.x` branch to Scala 2.10. This will require a few changes to these instructions.**
***

Things are a bit messier in 6.x because of the main/headless subproject split. We'll assume that you have the `6.x` branched cloned in `~/workspace/nl.master` and compiling with sbt. We are going to have to create two separate Eclipse projects: one for the "main" NetLogo project (basically, the one with all the GUI stuff) and one for the "headless" NetLogo project (actually the core NetLogo engine). We'll name those projects `nl.master` and `nl.master.headless` in Eclipse.

Go to your `~/workspace/nl.6.x` directory and run:

`./sbt "eclipse skip-parents=false"`

Notice the use of the `skip-parents=false` option. If you don't specify that, sbteclipse will generate only the `headless` subproject. (You can find more details about that in the [sbteclipse documentation](https://github.com/typesafehub/sbteclipse/wiki/Using-sbteclipse).)

If everything worked correctly, sbt should tell you:
```
[info] Successfully created Eclipse project files for project(s):
[info] headless
[info] NetLogo
```

The next step is to import both projects into Eclipse. In Eclipse, choose **File / Import... / General / Existing Projects Into Workspace**. If you select `~/workspace/nl.6.x` as the root directory, Eclipse should offer you to import a project named `nl.master`. That's good. Do that.

You will get a bunch of compile errors when Eclipse tries to build the newly imported project, but that is normal. Ignore that for now.

It is now time to import the `headless` subproject. Again, select **File / Import... / General / Existing Projects Into Workspace**, but this time, choose `~/workspace/nl.6.x/headless` as the root directory. This time, it will offer you to import a project named `headless`. That is, of course, the one you want. Once it is imported, you should probably change the name (using **File / Rename...**) to something like `nl.master.headless`, or whatever you prefer.

The last step will be to manually edit your `nl.6.x.headless/.classpath` file. This is because the classpath entries in the sbt definition of the headless subproject use relative paths. Eclipse interprets relative paths in its own special way, and in this context, it does not work.

The generated `.classpath` file looks something like:

```
<classpath>
  <classpathentry output="target/classes" path="src/main" kind="src"></classpathentry>
  <classpathentry output="target/test-classes" path="src/test" kind="src"></classpathentry>
  <classpathentry path="../lib_managed/jars/asm/asm-all/asm-all-3.3.1.jar" kind="lib"></classpathentry>
  <classpathentry path="../lib_managed/jars/org.picocontainer/picocontainer/picocontainer-2.13.6.jar" kind="lib"></classpathentry>
  <classpathentry kind="con" path="org.scala-ide.sdt.launching.SCALA_CONTAINER"></classpathentry>
  <classpathentry path="../lib_managed/jars/org.jmock/jmock/jmock-2.5.1.jar" kind="lib"></classpathentry>
  <!-- A BUNCH OF OTHER ENTRIES -->
  <classpathentry path="../lib_managed/jars/org.scalatest/scalatest_2.9.2/scalatest_2.9.2-1.8.jar" kind="lib"></classpathentry>
  <classpathentry path="org.eclipse.jdt.launching.JRE_CONTAINER" kind="con"></classpathentry>
  <classpathentry path="bin" kind="output"></classpathentry>
</classpath>
```
What you need to do is simply to replace every occurrence of `..` with `/nl.6.x` (or whatever you named your main project), either manually or by using a command like:

```
sed -i 's:\.\.:/nl\.6\.x:' headless/.classpath
```

Note that Eclipse interprets `/` as being the root of its workspace, not the root of your file system.

In any case, you should end up with something like:

```
<classpath>
  <classpathentry kind="src" output="target/classes" path="src/main"/>
  <classpathentry kind="src" output="target/test-classes" path="src/test"/>
  <classpathentry kind="lib" path="/nl.6.x/lib_managed/jars/asm/asm-all/asm-all-3.3.1.jar"/>
  <classpathentry kind="lib" path="/nl.6.x/lib_managed/jars/org.picocontainer/picocontainer/picocontainer-2.13.6.jar"/>
  <classpathentry kind="con" path="org.scala-ide.sdt.launching.SCALA_CONTAINER"/>
  <classpathentry kind="lib" path="/nl.6.x/lib_managed/jars/org.jmock/jmock/jmock-2.5.1.jar"/>
  <!-- A BUNCH OF OTHER ENTRIES -->
  <classpathentry kind="lib" path="/nl.6.x/lib_managed/jars/org.scalatest/scalatest_2.9.2/scalatest_2.9.2-1.8.jar"/>
  <classpathentry kind="con" path="org.eclipse.jdt.launching.JRE_CONTAINER"/>
  <classpathentry kind="output" path="bin"/>
</classpath>
```

Both projects should now build correctly (albeit with a few warnings that you can disable in your Eclipse project properties' **Java Compiler** section).

# Compiling with Eclipse vs. TestCompileBenchmarks

If you compile NetLogo with Eclipse and you then run the unit tests with `./sbt test`, you may notice that the `TestCompileBenchmarks` test is failing.

Here is what is happening:

`TestCompileBenchmarks` verifies that the bytecode generated by the NetLogo compiler matches the bytecode that is stored in `test/benchdumps/*.txt`.

The bytecode generated by the NetLogo compiler depends on the bytecode generated when NetLogo itself was compiled. Eclipse has its own Java compiler, which generates slightly different bytecode than the one generated by the regular javac compiler (which is used when compiling NetLogo with sbt). So a NetLogo version compiled with Eclipse will generate different bytecode and fail TestCompileBenchmarks.

The solution is simply to run `./sbt clean` before running the tests and everything will be properly recompiled with `javac`.

Also note that you won't get this problem if you run the tests with `./nightly.sh` because the script runs `git clean` before compiling, and this command also removes class files that were generated by Eclipse.
***
