## Description of builds

This diagram presents a wide-angle view of the NetLogo project. Each circle represents an `sbt` subproject. The circles with dashed borders indicate projects which aren't build on their own but are rather shared sources for each of their dependencies. Following the image, you will find a description of each build.

[[images/hexyproject.png]]

### Dist (`dist` in sbt)

The dist project packages NetLogo for release. It depends on NetLogo and Mac App. Note that certain tasks in `dist` may not work on all platforms. For instance, the Windows packaging task won't work on mac or vice-versa. You should only need to interact with this project when preparing to release NetLogo or changing something about the release.

### NetLogo GUI (`netlogo` in sbt)

The NetLogo project is the desktop NetLogo application. It depends on the JVM Parser and NetLogo Core projects. In general, if you want to run or test the latest version of NetLogo, this is the build you want to use. This project includes the code for NetLogo, as well as HubNet and 3D.

### NetLogo Headless (`headless` in sbt)

The NetLogo Headless project is a stripped-down version of NetLogo. It has a similar engine to NetLogo GUI and they both share an `api` exposed by the NetLogo Core project. NetLogo Headless doesn't include 3D, nor does it include hubnet. While not currently part of the NetLogo package, it is used to verify that the results of NetLogo Web match those of NetLogo Desktop.

### NetLogo Core (`netlogoCore` in sbt)

The NetLogo Core project is a shared-source project which includes files shared between NetLogo GUI and NetLogo Desktop. Files added to this project are compiled alongside each project and included with the jar produced by each of them. At the moment, this package contains only the code for the `shape` and `api` packages, although other packages are likely to be moved into this package as similarities are identified between NetLogo GUI and NetLogo Headless.

### Parser JVM (`parserJVM` in sbt)

The Parser JVM project builds the NetLogo parser for use in the JVM environment. It shares the source found in Parser Core with the Parser JS project. As such, the sources in the parser-jvm directory are only used in the JVM version of the parser. The parser itself consists of three packages: core, lex, and parse. The core package contains classes used in lex and parse as well as throughout the rest of NetLogo. lex and parse are the NetLogo lexer and parser, respectively.

### Parser JS (`parserJS` in sbt)

coming soon!

## Why is the build like this?

coming soon!

## How Do I..

Following are some common tasks one might have related to the build with some solutions. This list is woefully incomplete and please feel free to add questions if you need one answered.

### ...improve the codebase and reduce duplication?

coming soon!

### ...report a bug?

coming soon!

### ...find the source file I'm looking for?

This diagram should offer a good start:
[[images/wheresmyfile.png]]

### ...change something about the build?

coming soon!