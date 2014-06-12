# Major branches

The two main branches of NetLogo development are 5.x and modelruns.

The default branch is __5.x__. Further releases in this series are likely. Major changes are unlikely; likely changes include more models, more extensions, and bugfixes.

The __modelruns__ branch contains speculative work that may eventually become a NetLogo 6.0 release. The main feature differentiating it from 5.x is [[Model runs]].

The __headless__ branch has been moved!  It now resides in its own repository at NetLogo/NetLogo-Headless. It contains no Swing or any other GUI code.

## All branches

(note, as of March 2014, the following has fallen far out of date)

Below is an overview of the multitudinous branches in this repository.  The branches will be described by the following set of properties:

* **Active:** Whether or not active development still occurs on this branch (within approximately the last four months)
* **Primary Maintainers:** Who is doing the active development
* **Trimmed:** If the branch has a purposely-reduced feature set, it is "trimmed".  Trimmed branches **cannot** safely be merged into an upstream branch, because doing so would trim that upstream branch's feature set.
* **Purpose:** The purpose behind creating and maintaining a separate branch for the code therein

## 5.x
* **Active:** Yes
* **Primary Maintainers:** Frank
* **Trimmed:** No
* **Purpose:** NetLogo bugfixes for 5.x releases (where `x` > 0)

## 5.0.x-appletland
* **Active:** Maybe
* **Primary Maintainers:** Jason
* **Trimmed:** No
* **Purpose:** 5.0.x with hodge-podge applet enhancements 

## abmcorey
* **Active:** No
* **Primary Maintainers:** Corey
* **Trimmed:** No
* **Purpose:** A sandbox for Corey to play in for creating an ABMPLUS-/ModelSim-oriented version of NetLogo

## abmplus
* **Active:** No
* **Primary Maintainers:** Seth, Josh
* **Trimmed:** No
* **Purpose:** ???

## core, minimal
* **Active:** Yes
* **Primary Maintainers:** Seth
* **Trimmed:** ___Yes___
* **Purpose:** Stripping NetLogo down to its core components to make avant-garde development easier

core removes non-essential features (info tab, behaviorspace GUI, sdm, 3d, etc) but keeps most of the GUI. headless removes all GUI code. minimal strips things down even further (no extensions) and is a suitable place for experimental engine and compiler hacking. see [[core branch]]

## datagames
* **Active:** No
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Integrating NetLogo with DataGames

## deltatick
* **Active:** Yes
* **Primary Maintainers:** Aditi, Zifan
* **Trimmed:** ???
* **Purpose:** Carrying on with Michelle Wilkerson's work DeltaTick (a block-based programming environment in NetLogo)

## hubnet-conversions
* **Active:** No
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Abandoned attempt to convert org.nlogo.hubnet.mirroring to Scala and clean it up as a basis for doing model runs. Instead we ended up writing fresh code as a basis for model runs. This branch could be revived if the HubNet mirroring code turns out to have any future at all, but it probably doesn't.

## hubnet-protocols
* **Active:** No
* **Primary Maintainers:** Josh
* **Trimmed:** No
* **Purpose:** Supporting HubNet clients in any language

## hubnet-webapp
* **Active:** No
* **Primary Maintainers:** Sergey
* **Trimmed:** No
* **Purpose:** Making a HubNet web client

## java5
* **Active:** Yes
* **Primary Maintainers:** Jason
* **Trimmed:** ___Yes___
* **Purpose:** To be able to generate NetLogo 5.0.x builds that support Java 5. see [[Releasing]]

## modelruns
* **Active:** Yes
* **Primary Maintainers:** Corey, Nicolas
* **Trimmed:** No
* **Purpose:** Forward-looking NetLogo development (modelruns, 5.1+)

## modelruns-2.10
* **Active:** Yes
* **Primary Maintainers:** Nicolas
* **Trimmed:** No
* **Purpose:** Adding recordable model runs to NetLogo (utilizing Scala 2.10)

## signedjars
* **Active:** Yes
* **Primary Maintainers:** Jason
* **Trimmed:** ___Yes___
* **Purpose:** Creating a version of NetLogo that is distributable through Java WebStart

## signed-5.1
* **Active:** Yes
* **Primary Maintainers:** Jason
* **Trimmed:** ___Yes___
* **Purpose:** Creating a version of NetLogo 5.1 that is distributable through Java WebStart and includes model runs

## unbundle-previews
* **Active:** No
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Tinkering with the idea of lazily generating model preview images

## no-resize-on-zoom
## scala-2.11
## scala-2.11-magarcia-o3
## show-reviewtab-at-start
## signed-arthur
## signedjars
## tortoise-in-radius
## tortoise-old
## tortoise-scalajs
## tortoise-scalajs-opt
## unbundle-previews
## wip-clearall-notifies-listeners
## wip-mirror-all-the-things
## wip-mitosis-mark-two
## wip-seth-minus-and-reference-stuff
