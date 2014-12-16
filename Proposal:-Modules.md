The dev team has been talking about a module system that would fix the modularity problems of NetLogo while simultaneously adding better LevelSpace support. The module system also provides namespacing.

Proposed syntax
---

```
module inlined-module [
  globals [ my-global ]
  to-report my-reporter [ foo ]
    ...
  end
]

module external-module [ include "some-module.nl" ]
```

The procedures and variables from these would then be accessed as follows:

```
inlined-module:my-reporter 5
inlined-module:my-global
external-module:setup
```

Note that this just used verbose module names for clarity. Really code will likely use terse abbreviations, so don't let the long names scare you.
Interaction with LevelSpace
---

Modules could also be the prototypes for child models in LevelSpace. For example

```
module child-model [
  to setup
     do-stuff
  end
]

create-child-models 100 [ child-model:setup ]
ask child-models [ ask turtles [ fd 1 ] ]
```

This part certainly needs improvement. Note that user-defined procedure and variable names _must_ be prefixed no matter what in order for the compiler to know how to parse it.
