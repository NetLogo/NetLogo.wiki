Here lie Jason and Seth's notes about Seth's substantial compiler factoring of 2013-2014, which lives on the branch `wip-mitosis-mark-two` in the NetLogo-headless repository.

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
 * _Solution:_ Split each primitive into two separate classes. Each class in the new `core/prim` package is immutable and contains only the information the front end needs. The remaining information (and mutable gunk) stays in `prim`. The "core" prim classes extend `core.Instruction` (either `core.Commmand` or `core.Reporter`), which have been split off from the classes of the same name in the `nvm` package. A class called `Backifier` translates from core prims to full prims.

 * _Problem:_ `api.Token` mingles compiler concerns with engine concerns, because it has a `value` slot (of type `AnyRef`) which holds an instance of `nvm.Instruction`. (By using `AnyRef` a compile time dependency is avoided, but we need to avoid runtime dependencies too.)
 * _Solution:_ During lexing, instantiate `core.Instruction` objects, not `nvm.Instruction` objects. Later, make all new tokens in Backifier, swapping `nvm.Instruction` objects into the value slot.

 * _Problem:_ ...
 * _Solution:_ Replacement of `LetStuffer` and `LetScoper` with more-structured `LetVisitor`

## Status

Major changes remaining are:

  * move Backifier out of compile.front. (currently Backifier is instantiated in `front.FrontEnd` and then used inside `front.ExpressionParser`. yuck!) in order to do this we may need to split the AST classes like ReporterApp to make immutable "core" classes for use in the front end, same as the prim classes were split
  * is the whole LetVisitor thing resolved? I can't remember
  * resolve this grungy `syntax` vs `syntax2` stuff
  * actually do something about the `AnyRef` slot in the Token, or maybe just decide to punt on it. currently we make new tokens in Backifier, so the major problem (that the front end was instantiating `nvm.Instruction` objects during lexing) is already solved. so the `AnyRef` slot is ugly, but it's not a blocker on completing the divorce.

### Failing tests

as of 8/19/14:

>*** 10 TESTS FAILED ***
>
>ParserTests:
>
>- LetSameNameAsCommandProcedure2 *** FAILED ***
>  Expected "[There is already a procedure called A]", but got "[LET expected 2 inputs.]" (ParserTests.scala:14)
>
>- LetNameSameAsEnclosingCommandProcedureName *** FAILED ***
>  Expected "[There is already a procedure called BAZORT]", but got "[LET expected 2 inputs.]" (ParserTests.scala:14)
>
>- SameLocalVariableTwice1 *** FAILED ***
>  Expected "[Nothing named LOCALS has been defined]", but got "[Expected command.]" (ParserTests.scala:14)
>
>- SameLocalVariableTwice4 *** FAILED ***
>  Expected "[Nothing named LOCALS has been defined]", but got "[Expected command.]" (ParserTests.scala:14)
>
>- SameLocalVariableTwice5 *** FAILED ***
>  Expected "[Nothing named LOCALS has been defined]", but got "[Expected command.]" (ParserTests.scala:14)
>
>FrontEndExtrasTests:
>
>- isn't a reporter: 'gkhjfghkjfhjkg' *** FAILED ***
>  org.scalatest.exceptions.TestFailedException was thrown. (FrontEndExtrasTests.scala:46)
>
>TestPlotModels:
>
>- Plot With Bad Update Code Should Throw Exception on Load (headless only) *** FAILED ***
>  "[Nothing named WEIJEFWEF has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:268)
>  org.scalatest.exceptions.TestFailedException:
>
>- Plot With Bad Setup Code Should Throw Exception on Load (headless only) *** FAILED ***
>  "[Nothing named WEIJEFWEF has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:273)
>
>- Plot With Bad Pen Setup Code Should Throw Exception on Load (headless only) *** FAILED ***
>  "[Nothing named CREATE-FAILS has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:278)
>
>- Plot With Bad Pen Update Code Should Throw Exception on Load (headless only) *** FAILED ***
>  "[Nothing named CREATE-FAILS has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:283)