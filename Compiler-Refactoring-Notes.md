### Purpose

Here lie Jason and Seth's notes about Seth's substantial compiler factoring of 2013-2014, which lives on the branch `wip-mitosis-mark-two`.  We are documenting the state of things to build an understanding of the improved compiler and to hopefully bring the refactoring to completion.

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