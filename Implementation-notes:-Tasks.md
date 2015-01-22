An unorganized mass of notes, thoughts, to do items, etc.  This page hasn't been touched since late 2011, so consider it to be an outdated graveyard of implementation details and notes.

## ideas for tests

write a new, lambda based `__repeat`, perhaps to replace the current one. (note this may break a few existing models since the meaning of code such as `foreach xs [ repeat 5 [ print ? ] ]` will change, since ? will now refer to something else)

various combinations of reporter lambdas, command lambdas, repeat, let, and procedure variables. also more tests that involve agent-based aspects of NetLogo, so combinations of the above with ask, with of, etc.

write variadic tests for the variadic prims (map and foreach)

turtles trying to run a patch task, that kind of thing

nested command lambdas. nesting reporter lambdas in each other, in command lambdas, and vice versa.

more testing of repeat (which is handled specially by LocalsVisitor)

what about all those failures uncovered by disabling LocalsVisitor, aren't some
of them bugs I should fix? they would show up with __let

test error handling and error location reporting

port more of my Euler solutions from Scala. the more advanced ones should need lambda more. also turn the euler solutions
into tests and a benchmark.

## raw notes

uphill/downhill could take a lambda instead of a reference, right?

do we want to add "break" and/or "next/continue"?

make a whole series of task examples, maybe in a Tasks subfolder of Code Examples?

maybe Command Tasks example should demonstrate closing over a variable. maybe to make each crazy cat say something different

need "letreport", or named ? parameters, to do the y combinator

write down the stuff I was thinking about 3 groups of prims (list prims e.g. map, control prims e.g. ifelse, agent prims e.g. ask & with)

document the concise syntax (including the nullary check on prims besides 'task')

think more about my "set color task [ ifelse-value wealth < 10 [ red ] [ blue ] ] idea

make repeat use a task and pass a parameter as part of this work.  no more custom assembly.  hmm, that'll make it slower (will it?)  and it won't work with ask-concurrent anymore?  Termites doesn't use repeat, but its preview commands do.  or is that fixable by not using runExclusive but it making more like other code?

let's compile "task" out of existence

could this be optimized out of existence?

```
task [ search-for-chip ] :
procedure __lambda-1:[]{-T--}:
[0]_call:SEARCH-FOR-CHIP
[1]_done
```

the wrapper adds no info.

what about tasks in buttons and stuff, does that work? what about two of them?

hmm, "job" is even shorter than "ask". and doesn't rhyme with "ask"

command vs. reporter tasks: can we make these be a compile-time error instead?
    O> run task [5] => ERROR
    O> __ignore runresult task [__ignore 5] => ERROR
maybe it would help if we compiled "task" out of existence

can we make these be a compile-time error instead?
    run [__ignore ?] => ERROR
    __ignore runresult [?] => ERROR

we'll need to document that tasks don't work with other primitives you
might expect, like "ask".  in order to make that change we'd have to
drop support for ask-concurrent and turtle forever buttons in
combination with "ask".

rename "lambda" to "task" in the code, too?

add "runr" as a short version of "runresult"?

autoconvert "task" in old models to something else?

do we need a "compile-task" thing so we can make repeated running
of a string that takes arguments be fast?  (Michelle's use case)

it's a leak that Lambda.setup() calls c.let(...) but then doesn't
remove the bindings afterwards.  we should fix it eventually, either
by having LetMap use weak references, or by adding a c.unlet(...)
method to LetMap and just removing the bindings. (oh, is it more
than a leak? might it be somehow actually incorrect?)

maybe we should make *all* command blocks be Procedures, for example
for ask.  that's something I (and Forrest) have been thinking of doing
for years anyway.

couldn't more things in Procedure be constructor params? for example
pos & endPos

would be cool if the code (or maybe just the beginning of it) showed up
in the Procedure.displayName and/or the toString

## info & plans

### language changes so far

 * new types: command tasks and reporter tasks.
 * tasks may close over let variables and procedure variables
 * tasks ignore extra inputs
 * map/foreach/etc now expect a task. syntax is backward compatible.
 * `task`for making tasks to store, pass around, etc. looks at the first token to determine whether to report a command or a reporter lambda.
 * concise shorthand syntax: `map square xs`, `filter even? xs`, `reduce + xs`
  * shorthand syntax only applies to things that take inputs, so e.g. if f is nullary `map f xs` doesn't mean `map (task [f]) xs)`. exception: `task` allows nullary, so e.g. `task timer`
  * shorthand syntax doesn't apply if uses parens, so e.g. `map a b c` means `(map a b) c` but `map (a b) c` does what you expect
 * overloaded `run` and `runresult` for calling lambdas, made them variadic (default: no additional inputs)
 * `is-command-task?`, `is-reporter-task?`

### important code changes

 * org.nlogo.nvm.Closure (subclasses: CommandClosure and ReporterClosure) is our runtime representation of a lambda
 * ExpressionParser and LambdaVisitor handle lambda syntax
 * added `TYPE_COMMAND_LAMBDA`, `TYPE_REPORTER_LAMBDA` and `argEvalCommandClosure, `argEvalReporterClosure`

### implementation questions

 * lambda lifting: merge _call/_callreport with _calllambda/_calllambdareport? then we'd use _procedurevariable instead of _letvariable for the lambda's parameters
 * go back and make reporter lambdas work more like command lambdas?
 * merge TYPE_REPORTER_LAMBDA and TYPE_REPORTER_BLOCK (and same for commands)?

### to do, maybe

 * measure performance
 * try the Y combinator (e.g. http://dangermouse.brynmawr.edu/cs245/ycomb_jim.html) as a test
 * can we do more static checking of lambdas
  * did we lose any of the checking TemplateVisitor was doing?
  * did we lose boolean type checking and do we care? (e.g. filter, sort-by. anything with TYPE_BOOLEAN_BLOCK)
 * add apply (as well as funcall)
 * fix reporter task stack traces: http://trac.assembla.com/nlogo/ticket/1179

### design questions

 * do we like `task` and "command task" and "reporter task"?
 * nonlocal exits: does `stop` exit the lambda or the enclosing procedure? should we allow `report` from a command lambda inside a reporter procedure?
 * is this legit? `map 3 [1 2 3]` => `[3 3 3]`
 * deprecate string-based run/runresult?
  * maybe not, use cases include HubNet client-side programming, L-System General
  * many other current uses of run/runresult don't need the full ability to evaluate code, though. usually you just want to call a procedure whose name you have in a string, and maybe pass it some inputs. it would actually be better if you could pass the inputs without having to convert them to strings first.
 * maybe support [?x * ?x]. for readability, but also to avoid shadowing when nesting
 * what about crt, while, etc.
 * use cases. (any in models library?)
 * parsing ambiguities of square brackets? will giving square brackets more meanings mean beginners will accidentally write code with lambdas and then get confused? (maybe if you can't get a lambda without using ?, then there's no problem) right now we resolve it with `__force-lambda`
 * any agent-based aspects? close over current agent?
 * do we want to allow reporter lambdas containing commands, by allowing "report"?
 * do we want to add any other primitives for working with functions, like maybe compose, etc?
