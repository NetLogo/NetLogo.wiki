Here are Jason and Robert and Seth's notes about the great compiler factoring Seth began in 2013 and which continues to this day. It lives on the branch `wip-mitosis-mark-two` in the NetLogo-Headless repository.

## Goals

We want Tortoise to depend only on a subset of NetLogo which is clean, self-contained, and maintainable.

That subset should contain only the NetLogo parser and lexer (and some API packages). It should not include any of the JVM NetLogo engine.

The primary goal is to facilitate Tortoise development, but the cleaner architecture will also benefit any further development that is done on headless NetLogo.

![old arch](http://cl.ly/image/2B0B3d0O2339/Screen%20Shot%202014-08-19%20at%205.56.13%20PM.png)

![new arch](http://cl.ly/image/1e233B0H3L0t/687474703a2f2f636c2e6c792f696d6167652f3255304133443062326232712f53637265656e25323053686f74253230323031342d30382d31392532306174253230352e35362e3033253230504d2e706e67.png)

(The real new package structure is a little different, but only a little. See `dist/depend.graffle` on the branch.)

## Code changes

These were the major problems with the old code and how we addressed them.

 * _Problem:_ Classes representing primitives mingle compiler concerns with engine concerns.
 * _Solution:_ Split each primitive into two separate classes. Each class in the new `core/prim` package is an immutable plain case class and contains only the information the front end needs. The remaining information (and mutable gunk) stays in `prim`. The "core" prim classes extend `core.Instruction` (either `core.Commmand` or `core.Reporter`), which have been split off from the classes of the same name in the `nvm` package. A class called `Backifier` translates from core prims to full prims.

 * _Problem:_ `api.Token` mingles compiler concerns with engine concerns, because it has a `value` slot (of type `AnyRef`) which holds an instance of `nvm.Instruction`. (By using `AnyRef` a compile time dependency is avoided, but we need to avoid runtime dependencies too.)
 * _Solution:_ During lexing, instantiate `core.Instruction` objects, not `nvm.Instruction` objects. Later, make all new tokens in Backifier, swapping `nvm.Instruction` objects into the value slot.

 * _Problem:_ `let` was handled in a strange way. `LetScoper` determined the scope of let variables before the code had even been parsed; it didn't have an AST to work with so it had to count brackets itself and remember the extent of a variable by token numbers (e.g. "this let is in scope from token 7 through 25").
 * _Solution:_ This was tricky to fix; some reordering of phases is needed.

 * _Problem:_ Classes representing abstract syntax trees mingled parsing concerns with engine concerns.
 * _Solution:_ Have separate `core.AstNode` and `compile.AstNode` classes, similar to how we split the prim classes.

 * _Problem:_ Lots of dependencies of `parse` package on `api` package.
 * _Solution:_ Where appropriate, move stuff from `api` to `core`. In other cases, introduce new interfaces or split existing interfaces in two.

## Next steps

We're almost done:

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
 * Tortoise should actually depend only on `core`, not `api`. code should be pushed down from `api` to `core` as needed to make this happen. (by definition, this is the purpose of the the `core` vs `api` split.)
 * make core AST classes immutable?
     * right now they have a highly mutable API. it's not a dependency problem, but yuck.
 * Token.value: actually do something about the `AnyRef` slot in the Token, or maybe just decide to punt on it. currently we make new tokens in Backifier, so the major problem (that the front end was instantiating `nvm.Instruction` objects during lexing) is already solved. so the `AnyRef` slot is ugly, but it's not a blocker on completing the divorce. maybe we should have `class Token[T](..., val value: T); class api.ParsedToken extends Token[core.Instruction]; class nvm.CompiledToken extends Token[nvm.Instruction]` type of thing.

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


## Problems moving things from API to Core
Moving classes from `api` to `core` got complicated real fast (especially with `LogoList` and `CompilerException`) because a number of extensions expect those classes to be part of the `api` package. Moving these classes wholesale means breaking source code compatibility for extensions between JVM NetLogo and NetLogo-Headless. (Work in progress is on [this branch](https://github.com/NetLogo/NetLogo-Headless/tree/wip-mitosis-remove-parse-api-deps)

Options:
* Do it anyway
* See if we can cleverly extract minimal interfaces to `core` while leaving the classes themselves within `api`
* Move it and backport the changes to JVM NetLogo (6.x, presumably)