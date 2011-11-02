## Introducing Scala

Read "A Scalable Language", chapter 1 of the _Programming in Scala_ book at http://www.artima.com/pins1ed/ for a good introduction to what Scala is about. It's mainly prose, little code. To see code, look through the remaining book chapters or try _Scala by Example_, http://www.scala-lang.org/docu/files/ScalaByExample.pdf.

## Mixing Scala and Java

The main reference on this subject is "Combining Scala and Java", the last chapter of _Programming in Scala_.

Here is additional information on this that's relevant to NetLogo.

### Logo value types

 * beware, NetLogo numbers are java.lang.Double, not scala.Double!
 * beware, NetLogo booleans are java.lang.Boolean, not scala.Boolean

other types are the same in both languages: String, LogoList, etc.

### Constants

There is no way to declare a constant in a Scala class that looks like a constant from Java.
For example if you do:

```scala
object Foo { val x = 3 }
```

then from Java, x is Foo.x(), not Foo.x

### Singleton objects and companion objects

If you define a singleton object in Scala, then its methods are available from Java as if they were static class methods.  However
the object itself is only usable as Foo$.MODULE$.

### Enumerations

Using Java enums from Scala works fine.

There's no way to define an enum in Scala that makes it readably usable from Java. You can either use scala.Enumeration or case objects, but neither of them ends up producing values you can use as constants in Java; see "Constants" above.

Also, in Scala if I have a set of case objects that are like an enumeration, normally I want to make them inner objects, like this:

```scala
abstract sealed trait FileMode
object FileMode {
  case object None extends FileMode
  case object Read extends FileMode
  case object Write extends FileMode
  case object Append extends FileMode
}
```

But the inner-ness makes them inaccessible from Java without reflection. What we've done for some enumeration types that we really want to be usable from Java code is follow with:

```scala
object FileModeJ {
  import FileMode._
  val NONE = None
  val READ = Read
  val WRITE = Write
  val APPEND = Append
}
```

### Calling Scala setter methods from Java

If you have this in Scala:

```scala
var foo = ...
```

then you can get the value from Java with the getter foo(), but the setter isn't named foo(), it's named foo_=() in Scala, which means on the Java side it's named foo_$eq().

### Visibility

Scala has a lot more kinds of visibility then the Java ones of `public`, `private`, and so forth. You can make a member only visible within a certain package subtree, or only within the class and its subclasses (but not in other classes in the same package), and various other options. But be aware that javac doesn't know about any of this, so Java code may be able to access stuff that it isn't supposed to, just because javac doesn't know any better.

### Collections

For interoperability between Scala and Java collections, we use `scala.collection.JavaConverters`, not `scala.collection.JavaConversions`. The former requires explicit use of `asScala` and `asJava` which I prefer to magic invisible conversions.