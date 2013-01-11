This is rather brief, but it's a start. I can add coverage of particular topics on request. — Seth

See also [[Compiler architecture]], since the design of the compiler and the design of the engine are of course intertwined.

## Packages

The execution engine is in the `org.nlogo.agent`, `org.nlogo.nvm`, and `org.nlogo.job` packages. job depends on nvm; nvm depends on agent. (They all use the api package, of course.)

## `agent` package

This is where classes like World, Observer, Turtle, Patch, and Link are.

## `nvm` package

## `job` package


