Here lie Jason and Robert and Seth's notes about the substantial compiler factoring Seth began in 2013, which lives on the branch `wip-mitosis-mark-two` in the NetLogo-headless repository.

We are documenting the state of things to build an understanding of the improved compiler and to hopefully bring the refactoring to completion.

## Goals

The main goal is to reduce the amount of the NetLogo codebase that the Tortoise compiler depends on.

Tortoise should only depend on a subset of NetLogo which is clean, self-contained, and maintainable.

In particular, the only packages Tortoise ought to need are `compile.front`, `lex`, `parse`, and `api`.

Currently, in practice those packages depend on a ton of other stuff including engine packages like `agent` and `nvm`.

Let's fix it.

The primary goal is to facilitate Tortoise development, but the cleaner architecture will also benefit any further development that is done on headless NetLogo.

![old arch](http://cl.ly/image/2B0B3d0O2339/Screen%20Shot%202014-08-19%20at%205.56.13%20PM.png)

![new arch](http://cl.ly/image/2U0A3D0b2b2q/Screen%20Shot%202014-08-19%20at%205.56.03%20PM.png)

These diagrams are a bit out of date because they don't include the `core` package, which sits below the `api` package. See `dist/depend.graffle` in the NetLogo-headless repo for an up to date diagram. The eventual goal is that Tortoise will depend only on `core`, not `api`.

Note that we aren't only aiming to avoid compile-time dependencies. We don't want to depend on engine stuff at runtime, either. (Probably this new structure should be cemented by putting the code Tortoise uses in a separate JAR, and have Tortoise only depend on that JAR. Then the unwanted classes won't even be there at runtime so it will impossible for an accidental runtime dependency on them to slip by.)

## Code changes

Here are the specific problems with the old code and how we plan to address them.

 * _Problem:_ Classes representing primitives mingle compiler concerns with engine concerns.
 * _Solution:_ Split each primitive into two separate classes. Each class in the new `core/prim` package is an immutable plain case class and contains only the information the front end needs. The remaining information (and mutable gunk) stays in `prim`. The "core" prim classes extend `core.Instruction` (either `core.Commmand` or `core.Reporter`), which have been split off from the classes of the same name in the `nvm` package. A class called `Backifier` translates from core prims to full prims.

 * _Problem:_ `api.Token` mingles compiler concerns with engine concerns, because it has a `value` slot (of type `AnyRef`) which holds an instance of `nvm.Instruction`. (By using `AnyRef` a compile time dependency is avoided, but we need to avoid runtime dependencies too.)
 * _Solution:_ During lexing, instantiate `core.Instruction` objects, not `nvm.Instruction` objects. Later, make all new tokens in Backifier, swapping `nvm.Instruction` objects into the value slot.

 * _Problem:_ `let` was handled in a strange way. `LetScoper` determined the scope of let variables before the code had even been parsed; it didn't have an AST to work with so it had to count brackets itself and remember the extent of a variable by token numbers (e.g. "this let is in scope from token 7 through 25").
 * _Solution:_ This was tricky to fix. See below.

 * _Problem_: AgentTypeChecker/Optimizer trouble, in the context of `syntax2` elimination.
 * _Solution_: Change MiddleEnd so AgentTypeChecker runs before Optimizer and not after. Normally in compilers you check correctness first and then do correctness-preserving optimizations later. So it feels right for that reason. It's true that reordering phases is always a bit dangerous, but the two phases we are reordering are already adjacent. And furthermore, all AgentTypeChecker does is mutate `agentClassString`. So it's not surprising that we had a problem with that field. But it also suggests that if we just fix Optimizer's agentClassString handling, we shouldn't have any other issues, because AgentTypeChecker doesn't side-effect anything else.

## Next steps

These are very much in order.

### Relocate Backifier to `compile.middle`

As of 11/6, we have moved Backifier application out of ExpressionParser and into FrontEnd.  So now ExpressionParser in particular, and `compile.front` as a whole, produces only core ASTs.

as of 11/13 we've pulled Backifier out of front end and into the top level of `org.nlogo.compile`. so that's huge because `compile.front` no longer references `nvm`. but the last code we pushed before quitting, hungry and exhausted, doesn't even compile. the main source tree compiles but some of the tests don't. it's fixable, no fundamental difficulties, just a bunch of little issues to straighten out.

we're not sure yet whether to actually push Backifier into the middle end like we'd planned, or whether to leave it as something separate that sits between front and middle.

### Make core AST classes immutable

right now they have a highly mutable API

not clear exactly where this step goes in the ordering. might be OK to leave for later if waiting gets us to the divorce point sooner.

### Cut dependence on `nvm.prim`

this may be done by the time we've the previous steps? anyway, update `Depend.scala` to check it

### Cut dependence on `nvm`

cut the dependence of `compile.front` on `nvm` altogether

 * some trouble spots:
  * nvm.Procedure (use ProcedureDefinition instead?)
 * there may be additional trouble spots that `depend` will uncover

### Finishing touches

 * get rid of unused stuff in core AST classes?
 * any cleanup that could happen on FrontEndProcedure?
     * ProcedureDefinition, ProcedureDeclaration, FrontEndProcedure, Procedure... yuck, can this be improved?
 * get rid of `var token` in `core.Instruction`? as in, must it be a var?
 * not sure we should believe Namer's claim about `checkName` needing to be in it
 * remove back-end only prims from core.prim? (already done?)
 * make back-end instruction.token a real var, not an old style getter/setter pair?
 * lost toString methods on diffuse/hill prims?
 * deal with commented/deleted code?
 * prohibit `breed [mice]`, require the singular be included too
 * maybe fix: ugh: `class _let { var let: Let ... `
 * re-enable scalastyle in `nightly.sh` before proceeding?
 * try making Tortoise use `core/prim`
 * update the graffle
 * ugh what about extensions?

### Token.value

(optional?) actually do something about the `AnyRef` slot in the Token, or maybe just decide to punt on it. currently we make new tokens in Backifier, so the major problem (that the front end was instantiating `nvm.Instruction` objects during lexing) is already solved. so the `AnyRef` slot is ugly, but it's not a blocker on completing the divorce.

### Back end prims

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