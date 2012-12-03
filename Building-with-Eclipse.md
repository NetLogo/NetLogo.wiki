Right now, this page is very incomplete. If you have questions regarding the use of NetLogo with Eclipse, please direct them to the [netlogo-devel](https://groups.google.com/forum/#!forum/netlogo-devel) group and, hopefully, discussions that happen there will serve as a basis for updating this page. Or if you have anything that you would like to add directly to this this page, then by all means, please do!

# Getting Eclipse and the Scala IDE

The following is the setup used at the CCL by Nicolas Payette, as of December 2012. Other combinations of platforms/versions may work just as well, but have not been tested.

We currently use the "Eclipse IDE for Java Developers" package of Eclipse Indigo (3.7.2) under Ubuntu 12.04 64 bits, available here:

http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/indigosr2

The Scala plugin for Eclipse is marketed as the [Scala IDE](http://scala-ide.org/). It gathered somewhat of a bad reputation in its early days because it was fairly unstable, but those days are now far behind and it has become a very reliable and pleasant tool to use, especially since it's development has been brought under the [TypeSafe](http://typesafe.com/) umbrella.

The 2.1 branch has lots of nice features compared to the 2.0.x branch and is well worth going for. Implicit highlighting, in particular, is a game changer. We have been using the [nightlies](http://scala-ide.org/download/nightly.html) without problems for a while, but if you want to be on the safe side, you should get the milestone builds:

http://scala-ide.org/download/milestone.html

(Be sure to get the build for your version of Eclipse and **Scala 2.9.x**, as NetLogo currently uses Scala 2.9.2.)
