Here lie Jason and Seth's notes about Seth's substantial compiler factoring of 2013-2014, which lives on the branch `wip-mitosis-mark-two` in the NetLogo-headless repository.

We are documenting the state of things to build an understanding of the improved compiler and to hopefully bring the refactoring to completion.

## For next time

August 26 work session concluded with a tentative plan for fixing all of the current test failures by making some further changes to `_let` handling. Look for “Hey, this seems like a plan!” below.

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

 * _Problem:_ `let` was handled in a very strange way. `LetScoper` determined the scope of let variables before the code had even been parsed; it didn't have an AST to work with so it had to count brackets itself and remember the extent of a variable by token numbers (e.g. "this let is in scope from token 7 through 25").
 * _Solution:_ Replacement of `LetScoper` and `LetStuffer` with `LetVisitor`, which runs after ExpressionParser so it works on ASTs so the whole thing is much simpler.

## Next steps

These are very much in order.

### Fix or postpone tests

Buckle down, fix the failing tests. (Or perhaps consciously choose to comment out some tests and fix them in a later stage of work.)

### Figure out `let`

Resolve status of `let` handling. I'm having trouble remembering where I left this in April. It may actually be basically done. But I think some of the failing tests have to do with `let`. Some notes I still have on it:
 * need to add back in something that looks at the next token after a `_let` token and checks it against usedNames. (where to put it though? and exactly why did this stop working, actually?)
 * tc Let (6 failing), tc Links (2 failing), Links::LinkNotAllowed only started failing after ReferenceVisitor/AgentTypeChecker move (bafca5b), tc TypeChecking
 * make sure this is tested for somewhere (formerly LetScoperTests): https://github.com/NetLogo/NetLogo/issues/348 `test("let of task variable") ...`

### Eliminate duplicate syntax definitions

Fix this horrible thing where the core prims have `def syntax = ...`, and then the back-end prims have `def syntax2 = ...` with the same information repeated. This is a piece of the core/nvm split that I simply never got around to finishing. Maybe a first step would just be for Backifier to copy the syntax objects from the core prims to the back prims? that would at least fix the duplication in the code.

 * Who calls `syntax2`, anyway? I gave it that funny name so it could easily be grepped for. only the bytecode generator looks like it might be a real problem to fix up. currently in runs after Assembler. perhaps it could be moved to happen before Assembler, so that it would be operating on AST classes? or maybe I could look at what parts of the syntax Generator actually uses, and just store that? it's probably just argument types and return types? maybe just the argument types and return types are all that we ought to even store in AstNode, actually!!! because ExpressionParser is the last time we use that stuff. but it's hard because ExpressionParser passes AstNodes around internally in order to guide parsing. do I need to refactor ExpressionParser so that AstNodes only get constructed on the way back out, not on the way in? man.

### More fixups

Definitely fix any remaining failing tests before proceeding to the next step, which will be hairy. Including re-enabling `depend` in `nightly.sh` and fixing anything it finds:

 * maybe fix: ugh: "case class _let(var let: Let)"
 * fix `core/prim` dependency on `api.Let`. in core/prim/misc.scala. write up a full description of how _let and _letvariable are currently handled, before I try to redo it? parse.LetScoper creates Let objects with start and end slots
 * re-enable scalastyle in `nightly.sh` before proceeding?
 * re-enable Travis
 * maybe try making Tortoise use `core/prim` before proceeding, just as a sanity check that the front end is still usable by tortoise before we tear more stuff up

### Cut dependence on `nvm.prim`

cut the dependence of `compile.front` on `nvm.prim`. we need to move Backifier out of compile.front. (currently Backifier is instantiated in `front.FrontEnd` and then used inside `front.ExpressionParser`. yuck!) in order to do this we may need to split the AST classes like ReporterApp to make immutable "core" classes for use in the front end, same as the prim classes were split. (DETAILS IN OMNIFOCUS)

### Cut dependence on `nvm`

cut the dependence of `compile.front` on `nvm` altogether

 * some trouble spots:
  * AgentTypeChecker (hmm I reverted the change that moved AgentTypeChecker into the front end, because various transformations that occur in the middle end don't bother preserving agentClassString (when they swap new nvm.Instructions in for old), so the work done by AgentTypeChecker is getting lost:)
  * nvm.Procedure (use ProcedureDefinition instead?)
 * there may be additional trouble spots that `depend` will uncover

### Finishing touches

 * updated the graffle
 * ugh what about extensions?

### Token.value

(optional?) actually do something about the `AnyRef` slot in the Token, or maybe just decide to punt on it. currently we make new tokens in Backifier, so the major problem (that the front end was instantiating `nvm.Instruction` objects during lexing) is already solved. so the `AnyRef` slot is ugly, but it's not a blocker on completing the divorce.

## Failing tests

as of 8/19/14: `*** 10 TESTS FAILED ***`

### ParserTests

#### LetSameNameAsCommandProcedure2

test:

```
>  test("LetSameNameAsCommandProcedure2") {
>    declareBad("to b let a 5 end  to a end",
>               "There is already a local variable called A in the B procedure")
>  }
```

failure:

```
Expected "[There is already a procedure called A]", but got "[LET expected 2 inputs.]" (ParserTests.scala:14)
```

This must have broken when handling of `let` was moved from before ExpressionParser to after.

The old let code included a check that looked at the next token after a `_let` token and checked it against usedNames in order to issue errors like this one.

Now, the bad code is allowed to pass through, but Namer knows that `a` is a procedure (because StructureParser has already been through the entire program and found all the names of everything [except let variables]), so I bet the token stream becomes `_let _call _constdouble` which then of course fails to parse.

Not immediately obvious to me what the best fix might be. The two basic possible approaches seem to be:

* Catch it early: give Namer (probably) knowledge of `_let` and do the check there.
 * pro: in general, catching bad code sooner rather than later is cleaner and nicer. later phases can then rely on the goodness of the code
 * con: a basic premise of the structure of the Namer code is that tokens are handled one at a time.

* Catch it late: somehow disable the checking of the type of the 0th argument to `_let`, and just let it pass right through ExpressionParser, then catch the error in LetVisitor.
 * pro: centralizes let-related code in LetVisitor
 * con: used-name information has to be preserved and passed to LetVisitor so it can detect the problem and issue the right error message

August 26, we tried “catch it late” but ended up wading too deep into the complexity of ExpressionParser. It isn't obvious how to prevent a bogus token like `_call` from disrupting parsing. Maybe an elegant solution to that exists, but it seems hard to find, and if we try again next week, we'll have forgotten much of what we learned about ExpressionParser in this week's attempt.

Maybe we need to take the “catch it early” approach instead just on grounds of ease of implementation.

I'm concerned to preserve the purity and simplicity of Namer, so hacking Namer to sometimes gulp two tokens instead of one doesn't appeal to me. Is there another option?

Some incoherent, unfinished notes on this:

>When the input is `Token(_let _ident:FOO ...`, we need to prevent Namer from replacing the `_ident` token with something else. There are two ways we can do that. We can remove that token from the token stream, or we can replace it with something that Namer won't touch. What are the pros and cons? In order to replace it with something that Namer won't touch, we need to introduce some new class or new flag to distinguish these tokens. Just dropping the token avoids the need to add new flags or classes, but dropping a token seems like a weird/irregular thing to do. Also, if we dropped the token, we'd need a place to store the name of the variable, and there's no place for us to put it (at least unless we added a name slot to core.prim._let. 

>And would the new code run before Namer, or after Namer? Do we want to rewrite `_let _ident:FOO ...` to `_let:FOO ...`, dropping the token, and changing the syntax of `_let` to take only a single argument? Or do we leave the token in? We can't just leave it in there unaltered, or Namer will process it. But we could change it to something that Namer will skip over.

>Remember, Namer replaces occurrences of `_ident` with things like `_call`, `_turtlevariable`, and so forth.

But it's 8:40pm in Boston and Seth is sleepy and losing the capacity of rational thought, and we're running out of time.  Seth's gut feeling is that dropping a token is just weird and wrong. Dropping tokens is the kind of thing we would normally not do until parse time, and we're talking about adding code that goes before parsing. So my instinct is, add some code that runs before Namer that goes through the token stream, looks for `_let` tokens, and rewrites the following token to something that Namer will ignore. Maybe we need a new prim like uh `_letname`, or maybe actually we can reuse `_letvariable`?  So `let x ...` would become `_let _letvariable:X ...`, and since Namer only processes `_ident` tokens, Namer will ignore the `_letvariable`. Syntactically, `_letvariable` is a 0-input reporter, which is exactly what we need in order for it to parse.

Hey, this seems like a plan!

**ARGH**

Wed Sep 3, tried following the above plan, but ran into trouble.
We added LetNamer before Namer which rewrote `Ident("LET") Ident("X")` to `Ident("LET") Reporter(_letvariable)`
and this fixed some of the test failures. But it didn't fix `SameLocalVariableTwice1`, because Namer still has to assume that any name it doesn't know is a valid `_letvariable`, and that makes ExpressionParser issue the wrong error message for `SameLocalVariableTwice1`.

This has us thinking that basically we need to resurrect LetScoper, including the code that tracks bracket nesting. In a nutshell the reason is that we simply can't parse correctly (which includes issuing appropriate error messages for incorrect code) until identifiers have been resolved. So the elegance of waiting until after parsing is unachievable. But the ordering wasn't the ugliest thing about the old LetScoper code. The ugliest thing was the business of having to represent let scopes as ranges of token numbers. We propose to avoid that as follows.

The new order of phases will be: LetNamer, Namer, LetScoper, ExpressionParser.

What's different this time is that there will be no separate LetStuffer. Instead, the new LetScoper will combine the old LetScoper code with the old LetStuffer code. We'll connect ("stuff") each `_letvariable` with the proper `Let` right there on the spot.

Some additional code changes necessary in order to accomplish this:

 * `api.Let` moves to `core.Let`
 * `case class core.prim._let()` becomes `case class core.prim._let(let: Let)` (or maybe `Option[Let]` if we need to instantiate `core.prim._let` before the right `Let` is known; or, heresy, we could use null)

Does this make sense? Why did I think LetScoper and LetStuffer needed to be separate before? (Jason: "I'm sure we'll find out.")

**MORE ARGH**

Wed Sep 3, by the end of the evening we finished some poor quality first-draft code and pushed it, but it only just barely compiles and definitely doesn't run.

Too many things wrong with it to enumerate, but the most immediate problem is that `let` won't tokenize anymore because `core.prim._let` doesn't have a no-arg constructor anymore. (And we probably need to update Backifier for the new slot, too?)

#### LetNameSameAsEnclosingCommandProcedureName

```
  Expected "[There is already a procedure called BAZORT]", but got "[LET expected 2 inputs.]" (ParserTests.scala:14)
```

```
test("LetNameSameAsEnclosingCommandProcedureName") {
   declareBad("to bazort let bazort 5 end",
               "There is already a procedure with that name")
  }
```

This is like the last one, but for the recursive case. We should fix these both at once.

#### SameLocalVariableTwice

tests:

```
  test("SameLocalVariableTwice1") {
    declareBad("to a1 locals [b b] end",
               "Nothing named LOCALS has been defined")
  }
  test("SameLocalVariableTwice4") {
    declareBad("to a4 locals [b] let b 5 end",
               "Nothing named LOCALS has been defined")
  }
  test("SameLocalVariableTwice5") {
    declareBad("to a5 [b] locals [b] end",
               "Nothing named LOCALS has been defined")
  }
```

failures:

```
- SameLocalVariableTwice1 *** FAILED ***
  Expected "[Nothing named LOCALS has been defined]", but got "[Expected command.]" (ParserTests.scala:14)
- SameLocalVariableTwice4 *** FAILED ***
  Expected "[Nothing named LOCALS has been defined]", but got "[Expected command.]" (ParserTests.scala:14)
- SameLocalVariableTwice5 *** FAILED ***
  Expected "[Nothing named LOCALS has been defined]", but got "[Expected command.]" (ParserTests.scala:14)
```

Also related to the `let-`handling changes. Now that LetVisitor runs last, when Namer sees an identifier it doesn't know about, it assumes it might be a `_letvariable` and just lets it through. But then of course ExpressionParser chokes on it; `_letvariable` isn't a command.

It seems to me that both the "catch it early" and "catch it late" strategies described above would be equally good fixes here.

### FrontEndExtrasTests

```
- isn't a reporter: 'gkhjfghkjfhjkg' *** FAILED ***
  org.scalatest.exceptions.TestFailedException was thrown. (FrontEndExtrasTests.scala:46)
```

This is probably getting through as a presumed `_letvariable`

### TestPlotModels

```
- Plot With Bad Update Code Should Throw Exception on Load (headless only) *** FAILED ***
  "[Nothing named WEIJEFWEF has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:268)
  org.scalatest.exceptions.TestFailedException:
- Plot With Bad Setup Code Should Throw Exception on Load (headless only) *** FAILED ***
  "[Nothing named WEIJEFWEF has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:273)
- Plot With Bad Pen Setup Code Should Throw Exception on Load (headless only) *** FAILED ***
  "[Nothing named CREATE-FAILS has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:278)
- Plot With Bad Pen Update Code Should Throw Exception on Load (headless only) *** FAILED ***
  "[Nothing named CREATE-FAILS has been defined]" did not equal "[Expected command.]" (TestPlotModels.scala:283)
```

same as SameLocalVariableTwice above, I think