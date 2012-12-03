Right now, this page is very incomplete. If you have questions regarding the use of NetLogo with Eclipse, please direct them to the [netlogo-devel](https://groups.google.com/forum/#!forum/netlogo-devel) group and, hopefully, discussions that happen there will serve as a basis for updating this page. Or if you have anything that you would like to add directly to this this page, then by all means, please do!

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

The procedure for generating the NetLogo project files is different depending on the version of NetLogo that you want to build, because NetLogo got split into two different sbt projects on the 5.1 branch (a "main" project, and a "headless" subproject, or however we end up naming it). The 5.0.x branch was one big project. We'll start with that.

The following instructions will assumed that you have already cloned a NetLogo branch and that you have the sbt build working. See [[Building]] if that is not yet the case.

## For the 5.0.x branch

Go to your main repo directory and ask sbt to run the `eclipse` command:

`./sbt eclipse`

This will generate both the Eclipse `.project` and `.classpath` files based on the sbt definition of the NetLogo project. Next, go into Eclipse and choose **File / Import... / General / Existing Projects Into Workspace**. Choose your main repo directory as the projects root directory. Eclipse should find the project files and import NetLogo as a perfectly working Eclipse project.

You may get a few "The serializable class  does not declare a static final serialVersionUID field of type long" warnings, but you can disable those in the **Java Compiler** section of your Eclipse project properties if they bother you.

That's all there is to it.

## For the 5.1 branch

