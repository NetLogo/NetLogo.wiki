# 5.x extension plans

At the very least, standardizing branch names and depending on the NetLogo version from ccl.northwestern.edu as opposed to "../.."  More than that may be a waste of time in the absense of 5.3

In addition, a script in NetLogo to enforce that the correct branch is submoduled would be nice.

# 6.x extensions plans

## Dynamic Extensions Updates

In 6.x, extensions will get their own release cycles that should move a faster pace than NetLogo itself.  In order to achieve this, the following needs to happen:

### In the officially supported extensions

* Standardized build across all shippable extensions
  * Standardize tests, updates, etc
  * Standardize branch name
  * Pull in things like build.sbt from an outside source (to get things like netlogo updates)
  * Include metadata on version of extension
* Create location for extensions to be uploaded (ccl.northwestern.edu seems as good a palce as any)
* Auto create an index (via apache directory listings?)

### In NetLogo itself

* Remove bundling of extensions
* Open question: Continue to bundle?  No reason not to for certain core extensions
* Extensions manager interface
  * Allow checking for updates
* Link from `extensions` keyword to aforementioned interface
* Put extensions in an application data directory, as opposed to the NetLogo installation directory so as to allow multiple users on the same computer with a system level installation of NetLogo can have different extensions, a la firefox

### Move primitives to extensions

A relevant ticket is [“ many NetLogo primitives should be moved to extensions”](https://github.com/NetLogo/NetLogo/issues/574)

This section is largely TBD and can happen over multiple release of 6.x.  The first ones to grab are probably the movie primitives as a proof of concept.  Whether the extension truly moves out of NetLogo's codebase into another repository or not is left to the discretion of the mover.

# Headless extension plans

Stop bundling extensions in headless.
