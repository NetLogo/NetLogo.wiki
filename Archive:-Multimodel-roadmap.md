# Multiple Models Roadmap

> Note: This page has been deprecated

In short, the goal is to change [this answer in the faq](https://ccl.northwestern.edu/netlogo/docs/faq.html#multimodels)

## Phase 1 - Break apart NetLogo

Finish NetLogo being broken apart into 7 distinct parts that have no static members.  The enforcement of the dependency tree will be through Depend, and that piece of NetLogo's puzzle becomes very important.  Changes to Depend will likely require an act of congress.

* api/core - only case classes and traits
  * api.compiler would house traits that conforming compilers would implement
  * prims also go in here
  * also the event framework interfaces, divorced from the component hierarchy
  * nlogo file case classes also go in here (pulled from headless)
* compiler - the compiler, implements api.compiler.*
  * only depends on api/core, if at all!
  * nlogo file reading goes in here
* nvm - the engine, implements api.nvm
  * only depends on api/core
  * for tasks that need a compiler, a conforming compiler must be passed
* gui - the graphic user interface sans authoring
  * shouldn't need an api.gui, but it may if one of the other pieces has to consume it in some way
  * only depends on api/core
* authoring - the gui parts that relate to authoring
  * split apart from the gui so that things like levelspace and hubnet can open in "non authoring" ways
  * probably don't need an api.gui
* app - the top level that ties it all together
  * implements api.event
  * remove pico container
  * remove static references, and manually inject the different parts together
  * should be immensely tiny
  * three different apps
    * app.headless - uses only compiler, nvm
    * app.nonauthoring (need a better name) - uses compiler, nvm, gui
      * hubnet client should be a configuration of this
    * app.full (uses everything)

## Phase 2 - Make 3D an extension

The goal of Phase 2 is to make it so that the compiler doesn't need to know what 3D even is.  All netlogo files can be 3D netlogo files by included the 3D extension.

The following work will have to be done:

* Enhance extensions to have the ability to provide an alternate implementation of api.Workspace
* Enhance api.Workspace to have the necessary methods to do all nvm related things
* Enhance extensions to be able to write parameters to the nlogo file
* Enable extensions the ability to add turtle builtins
* Enable extensions to have access to certain view properties (to turn off the main view, for instance)
* Cordon off 3D view into the extension
  * the view uses the alternate implementation of the workspace that is held by the extensions memory
  * create xyz versions of the overridden primitives
    * classic 2d primitives will just assume a zcor of 0
  * fix reading of nlogo3d files (with a specialized converter)

## Phase 3 - "New" opens a new model

This should actually be straightforward if Phase 1 and 2 go as planned, but will require a lot of menu testing to make sure that it behaves like multiple windows on different operating systems in the same way that people have come to expect from things like Firefox.  Unless we should go with a tabbed interface....
