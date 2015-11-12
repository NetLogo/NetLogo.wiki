# Major branches

The two main branches of NetLogo development are 5.x and hexy.

The default branch is __5.x__. There is one additional release planned on 5.x - 5.2.2. At this point, only documentation and critical bugfix changes will be considered for this branch.

The __hexy__ branch contains work that will appear in a future, binary-incompatible release of NetLogo. New features and bugfixes are welcome. Please note that the directory structure of hexy will very likely change dramatically sometime in January and be aware that your pull requests may need to be rebased at that point in order to make them merge cleanly.

## All branches

Below is an overview of the multitudinous branches in this repository.  The branches will be described by the following set of properties:

* **Active:** Whether or not active development still occurs on this branch (within approximately the last four months)
* **Primary Maintainers:** Who is doing the active development
* **Trimmed:** If the branch has a purposely-reduced feature set, it is "trimmed".  Trimmed branches **cannot** safely be merged into an upstream branch, because doing so would trim that upstream branch's feature set.
* **Purpose:** The purpose behind creating and maintaining a separate branch for the code therein

---------------------

# Active

## 5.x
* **Active:** Yes
* **Primary Maintainers:** Robert
* **Trimmed:** No
* **Purpose:** NetLogo bugfixes for 5.x releases (where `x` >= 2)

## hexy
* **Active:** Yes
* **Primary Maintainers:** Robert
* **Trimmed:** No
* **Purpose:** Continued feature development and enhancement for NetLogo. Will contain both the desktop and headless compiler changes when ready for release. Upgrades to Java 8 and Scala 2.11.

## 6.x
* **Active:** No
* **Primary Maintainers:** N/A
* **Trimmed:** No
* **Purpose:** Forward-looking NetLogo development (hexy+)

## java5
* **Active:** No
* **Primary Maintainers:** N/A
* **Trimmed:** ___Yes___
* **Purpose:** To be able to generate NetLogo 5.0.x builds that support Java 5. see [[Releasing]]

---------------------

# Tags of interest

The following are tags of old branches of development that may be of interest sometime in the future

* **5.0.x-appletland** (Jason) - with hodge-podge applet enhancements 
* **abmcorey** (Corey) - A sandbox for Corey to play in for creating an ABMPLUS-/ModelSim-oriented version of NetLogo
* **datagames** (Seth) - Integrating NetLogo with DataGames
* **hubnet-conversions** (Seth) - Abandoned attempt to convert org.nlogo.hubnet.mirroring to Scala and clean it up as a basis for doing model runs. Instead we ended up writing fresh code as a basis for model runs. This branch could be revived if the HubNet mirroring code turns out to have any future at all, but it probably doesn't.
* **hubnet-protocols** (Josh) - Supporting HubNet clients in any language
* **hubnet-webapp** (Sergey) - Making a HubNet web client
* **signed-arthur** (Jason) - Some version of the signedjars above?  Only two commits different
* **signedjars** (Jason) - Creating a version of NetLogo that is distributable through Java WebStart
* **tortoise-scalajs-opt** (Jason) - Branch off headless with a scala implementation of the engine
* **abmplus** (Seth, Josh) - ???
* **unbundle-previews** (Seth) - Tinkering with the idea of lazily generating model preview images. Could be revived. The idea is to grab model preview images on the fly from the net, instead of chewing up tons of disk space bundling them.
* **wip-clearall-notifies-listeners** (Seth, Nicolas) - Incomplete attempt to fix [#438](https://github.com/NetLogo/NetLogo/issues/438). Could be useful if attempted again. See the issue for details.

---------------------

# Delete

## core, minimal
* **Active:** No
* **Primary Maintainers:** Frank, if anyone
* **Trimmed:** ___Yes___
* **Purpose:** Stripping NetLogo down to its core components to make avant-garde development easier

core removes non-essential features (info tab, behaviorspace GUI, sdm, 3d, etc) but keeps most of the GUI. headless removes all GUI code. minimal strips things down even further (no extensions) and is a suitable place for experimental engine and compiler hacking. see [[core branch]]

Seth says: “core could probably be changed to a tag in case anyone ever wants to revive it (though if they do, just starting over might be easier). I'm certain I will never revive it myself.”

These branches were primarily used by Seth, but haven't been touched in about 2 years.

## deltatick
* **Active:** No
* **Primary Maintainers:** Aditi, Zifan
* **Trimmed:** Not quite, but very much behind 5.x
* **Purpose:** Carrying on with Michelle Wilkerson's work DeltaTick (a block-based programming environment in NetLogo)
