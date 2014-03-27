# Major branches

The three main branches of NetLogo development are 5.0.x, master, and headless.

The default branch is __5.0.x__. Further releases in this series are likely. Major changes are unlikely; likely changes include more models, more extensions, and bugfixes.

The __master__ branch contains speculative work that may eventually become a NetLogo 5.1 or 6.0 release. The main feature differentiating it from 5.0.x is [[Model runs]].

The __headless__ branch is the basis for work on Tortoise and Teletortoise. It contains no Swing or any other GUI code.

## All branches

(note, as of March 2014, the following has fallen far out of date)

Below is an overview of the multitudinous branches in this repository.  The branches will be described by the following set of properties:

* **Active:** Whether or not active development still occurs on this branch (within approximately the last four months)
* **Primary Maintainers:** Who is doing the active development
* **Trimmed:** If the branch has a purposely-reduced feature set, it is "trimmed".  Trimmed branches **cannot** safely be merged into `master`, because doing so would subsequently trim `master`'s feature set.
* **Purpose:** The purpose behind creating and maintaining a separate branch for the code therein

## 5.0.x
* **Active:** Yes
* **Primary Maintainers:** Jason, Nicolas
* **Trimmed:** No
* **Purpose:** NetLogo bugfixes for 5.0.x releases (where `x` > 3)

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

## core, headless, minimal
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

## master
* **Active:** Yes
* **Primary Maintainers:** Jason, Nicolas
* **Trimmed:** No
* **Purpose:** Forward-looking NetLogo development (modelruns, 5.1+)

## modelruns
* **Active:** Yes
* **Primary Maintainers:** Nicolas
* **Trimmed:** No
* **Purpose:** Adding recordable model runs to NetLogo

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