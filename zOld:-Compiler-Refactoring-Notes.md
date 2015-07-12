Here are Jason and Robert and Seth's notes about the epic compiler refactoring Seth began in 2013 and which more or less concluded in early 2015.

The main associated pull request is https://github.com/NetLogo/NetLogo-Headless/pull/22 (which merged the toddler-aged `wip-mitosis-mark-two` branch), but see also https://github.com/NetLogo/NetLogo-Headless/pull/25 and https://github.com/NetLogo/NetLogo-Headless/pull/27. The successful completion of this work enabled the follow-on Scala.js-based work in https://github.com/NetLogo/NetLogo-Headless/pull/34.

## Goals

We want [[NetLogo Web]] (the port of NetLogo from the JVM to JavaScript/HTML5) to depend only on a subset of NetLogo which is clean, self-contained, and maintainable.

That subset should contain only the NetLogo parser and lexer (and some API packages). It should not include any of the JVM NetLogo engine.

The primary goal is to facilitate Tortoise development, including making Tortoise allow NetLogo to be compiled in-browser.

### Why else is the new architecture better?

The cleaner architecture will also benefit any further development that is done on headless NetLogo (if it turns out to have any other future besides as a reference implementation for Tortoise, e.g. as a possible new basis for HubNet).

Why cleaner? It's about modularity, and performance, and about getting performance without compromising modularity.

It keeps data structures used during parsing separate from data structures used by the engine. This does wonders for separation of concerns and modularity.

Having the data structures for parsing be separate allows them to be elegant, parsimonious, and immutable.

Meanwhile, the data structures used in the engine can be as grungy as they need to be. They have two major reasons for being grungy: 1) because unlike the compiler, the engine must be fast, and is highly tuned for performance; and 2) because we can't clean up everything all at once and this round of work is about cleaning up the compiler. It would be nice to clean up the engine too but it would be a separate project.

### Old architecture

![old arch](http://cl.ly/image/2B0B3d0O2339/Screen%20Shot%202014-08-19%20at%205.56.13%20PM.png)

### New architecture (proposed)

![new arch](http://cl.ly/image/2M1L0W0L2d40/Screen%20Shot%202014-12-04%20at%208.49.14%20PM.png)

## Code changes

These were the major problems with the old code and how we addressed them.

 * _Problem:_ Classes representing primitives mingle compiler concerns with engine concerns.
 * _Solution:_ Split each primitive into two separate classes. Each class in the new `core/prim` package is an immutable plain case class and contains only the information the front end needs. The remaining information (and mutable gunk) stays in `prim`. The "core" prim classes extend `core.Instruction` (either `core.Commmand` or `core.Reporter`), which have been split off from the classes of the same name in the `nvm` package. A class called `Backifier` translates from core prims to full prims.

 * _Problem:_ `api.Token` mingles compiler concerns with engine concerns, because it has a `value` slot (of type `AnyRef`) which holds an instance of `nvm.Instruction`. (By using `AnyRef` a compile time dependency is avoided, but we need to avoid runtime dependencies too.)
 * _Solution:_ During lexing, instantiate `core.Instruction` objects, not `nvm.Instruction` objects. Later, make all new tokens in Backifier, swapping `nvm.Instruction` objects into the value slot.

 * _Problem:_ `let` was handled in a strange way. `LetScoper` determined the scope of let variables before the code had even been parsed; it didn't have an AST to work with so it had to count brackets itself and remember the extent of a variable by token numbers (e.g. "this let is in scope from token 7 through 25").
 * _Solution:_ This was tricky to fix; some reordering of phases was needed.

 * _Problem:_ Classes representing abstract syntax trees mingled parsing concerns with engine concerns.
 * _Solution:_ Have separate `core.AstNode` and `compile.AstNode` classes, similar to how we split the prim classes.

 * _Problem:_ Lots of dependencies of `parse` package on `api` package.
 * _Solution:_ Where appropriate, move stuff from `api` to `core`. In other cases, introduce new interfaces or split existing interfaces in two.

## Final steps

The last pieces of work needed were:

 * merge Robert's branch onto `wip-mitosis-mark-two`
 * build a new artifact containing everything, and make it work with Tortoise
 * build a separate artifact containing only the parser, and make it work with Tortoise
 * rebase the branch into some semblance of cleanliness, historically
 * merge the branch onto master

## Possible future cleanups

 * get rid of unused stuff in core AST classes?
 * any cleanup that could happen on FrontEndProcedure?
     * ProcedureDefinition, ProcedureDeclaration, FrontEndProcedure, Procedure... yuck, can this be improved?
 * get rid of `var token` in `core.Instruction`? as in, must it be a var?
 * remove back-end only prims from core.prim? (already done?)
 * make back-end instruction.token a real var, not an old style getter/setter pair?
 * lost toString methods on diffuse/hill prims?
 * prohibit `breed [mice]`, require the singular be included too
 * maybe fix: ugh: `class _let { var let: Let ... `
 * make core AST classes immutable?
     * right now they have a highly mutable API. it's not a dependency problem, but yuck.
 * Token.value: actually do something about the `AnyRef` slot in the Token, or maybe just decide to punt on it. currently we make new tokens in Backifier, so the major problem (that the front end was instantiating `nvm.Instruction` objects during lexing) is already solved. so the `AnyRef` slot is ugly, but it's not a blocker on completing the divorce. maybe we should have `class Token[T](..., val value: T); class api.ParsedToken extends Token[core.Instruction]; class nvm.CompiledToken extends Token[nvm.Instruction]` type of thing.
  * See if `_task` can be removed in favor of `_reportertask` and `_commandtask`

#### Back end prim arg refactoring

since we're holding off until Assembler to instantiate the prim classes,
we could do this:

```scala
package org.nlogo.prim

class _plus(arg0: nvm.Reporter, arg1: nvm.Reporter) {
  def report(context: nvm.Context) =
    arg0.reportDoubleValue + arg1.reportDoubleValue
}
```

which is a lot cleaner than the current grubby `args`/`arg0`/`arg1`/... stuff.

We might want to add `def args = Seq(arg0, Arg1) = ...` just so we can do things like print out the assembled code. Though I suppose reflection could accomplish the same thing.