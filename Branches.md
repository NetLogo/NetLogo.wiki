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

## core, minimal
* **Active:** Yes
* **Primary Maintainers:** Seth, Frank?
* **Trimmed:** ___Yes___
* **Purpose:** Stripping NetLogo down to its core components to make avant-garde development easier

core removes non-essential features (info tab, behaviorspace GUI, sdm, 3d, etc) but keeps most of the GUI. headless removes all GUI code. minimal strips things down even further (no extensions) and is a suitable place for experimental engine and compiler hacking. see [[core branch]]

## java5
* **Active:** Yes
* **Primary Maintainers:** Frank
* **Trimmed:** ___Yes___
* **Purpose:** To be able to generate NetLogo 5.0.x builds that support Java 5. see [[Releasing]]

## modelruns
* **Active:** Yes
* **Primary Maintainers:** Corey, Frank
* **Trimmed:** No
* **Purpose:** Forward-looking NetLogo development (modelruns, 5.1+)

---------------------

# Tag and delete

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

## datagames
* **Active:** No
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Integrating NetLogo with DataGames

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

## signed-arthur
* **Active:** ???
* **Primary Maintainers:** Jason
* **Trimmed:** No
* **Purpose:** Some version of the signedjars above?  Only two commits different

## signedjars
* **Active:** Yes
* **Primary Maintainers:** Jason
* **Trimmed:** ___Yes___
* **Purpose:** Creating a version of NetLogo that is distributable through Java WebStart

## tortoise-scalajs-opt
* **Active:** No
* **Primary Maintainers:** Jason
* **Trimmed:** No
* **Purpose:** Branch off headless with a scala implementation of the engine

---------------------

# Delete

## abmplus
* **Active:** No
* **Primary Maintainers:** Seth, Josh
* **Trimmed:** No
* **Purpose:** ???

## signed-5.1
* **Active:** Yes
* **Primary Maintainers:** Jason
* **Trimmed:** ___Yes___
* **Purpose:** Creating a version of NetLogo modelruns that is distributable through Java WebStart and includes model runs.  Maybe change to signed-6.0?

## no-resize-on-zoom
* **Active:** No
* **Primary Maintainers:** Bryan?
* **Trimmed:** No
* **Purpose:** Feature stream related to bug #485 that has been fixed

## deltatick
* **Active:** Yes
* **Primary Maintainers:** Aditi, Zifan
* **Trimmed:** ???
* **Purpose:** Carrying on with Michelle Wilkerson's work DeltaTick (a block-based programming environment in NetLogo)

## modelruns-2.10
* **Active:** No
* **Primary Maintainers:** Nicolas
* **Trimmed:** No
* **Purpose:** A first version of modelruns using Scala 2.10. Long superseded by the main modelruns branch.

## show-reviewtab-at-start
* **Active:** No
* **Primary Maintainers:** Nicolas
* **Trimmed:** No
* **Purpose:** Small feature branch for modelruns. Already merged in the modelruns branch. Should be deleted.

## wip-mirror-all-the-things
* **Active:** No
* **Primary Maintainers:** Nicolas
* **Trimmed:** No
* **Purpose:** That branch was created with the purpose of adding mirrorables for non-visible model state (e.g., agent variables). Work on that did not get very far, and the branch should be deleted. If this project is ever revived, it should be branched off the main modelruns branch.

# Undetermined

---------------------

## unbundle-previews
* **Active:** No
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Tinkering with the idea of lazily generating model preview images

## scala-2.11
* **Active:** ???
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Looks like something merged off headless.  Should be moved over to NetLogo-Headless?

## scala-2.11-magarcia-o3
* **Active:** ???
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Looks like something merged off headless.  Should be moved over to NetLogo-Headless?

## wip-clearall-notifies-listeners
* **Active:** No. Last commit Oct 8th
* **Primary Maintainers:** Seth, Nicolas
* **Trimmed:** No
* **Purpose:** Incomplete attempt to fix [#438](https://github.com/NetLogo/NetLogo/issues/438). Could be useful if attempted again. See the issue for details.

## wip-mitosis-mark-two
* **Active:** ??? Last commit Oct 4th
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** Seems to be based off headless, move over to NetLogo-Headless?

## wip-seth-minus-and-reference-stuff
* **Active:** ??? Last commit April 4th!!
* **Primary Maintainers:** Seth
* **Trimmed:** No
* **Purpose:** ???
