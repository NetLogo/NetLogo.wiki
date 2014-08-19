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

Note that we aren't only aiming to avoid compile-time dependencies. We don't want to depend on engine stuff at runtime, either. (Probably this new structure should be cemented by putting the code Tortoise uses in a separate JAR, and have Tortoise only depend on that JAR. Then the unwanted classes won't even be there at runtime so it will impossible for an accidental runtime dependency on them to slip by.)

These diagrams are a bit out of date because they don't include the `core` package, which sits below the `api` package. See `dist/depend.graffle` in the NetLogo-headless repo for an up to date diagram. The eventual goal is that Tortoise will depend only on `core`, not `api`.

## Code changes

Here are the specific problems with the old code and how we plan to address them.

 * _Problem:_ Classes representing primitives mingle compiler concerns with engine concerns.
 * _Solution:_ Split each primitive into two separate classes. The one in the new `core/prim` package contains only the information the front end needs. The remaining information says in `prim`.

 * _Problem:_ `api.Token` mingles compiler concerns with engine concerns, because it has a `value` slot (of type `AnyRef`) which holds an instance of `nvm.Instruction`. (By using `AnyRef` a compile time dependency is avoided, but we need to avoid runtime dependencies too.)

 * _Problem:_ AST classes are mutable. (Not a dependency problem per se, but very ugly.)
 * _Solution:_ Have two separate sets of AST classes. The old ones stay 

New packages: `core/prim`, `core/prim/etc`.

...

## Status

The refactoring branch is substantially divergent from `master`.  Major changes in the branch include:

  * Addition of `org.nlogo.core.prim`
  * Addition of `org.nlogo.compile.front.Backifier` for converting `core.prim` objects to `nvm` equivalents
  * Replacement of `LetStuffer` and `LetScoper` with more-structured `LetVisitor`

Major changes remaining are:

  * ???

Also, the following tests are failing, as of 8/19/14:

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