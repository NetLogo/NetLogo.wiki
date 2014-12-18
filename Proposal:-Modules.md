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

Proposed Semantics
---
Using the `module` keyword introduces a newly named " identifier scope". All code contained inside the module definition should be written as though it were an ".nls" file included in some nlogo model. Correspondingly, ".nls" files may be used as modules without any need for code changes.

The rules for module naming are as follows:
* No module name may conflict with the name of an extension, breed, procedure, primitive, or any other module.
* Module names follow the same rules as other NetLogo identifiers, but must not contain `:`.

All identifiers defined within a module (globals, breeds, procedures, extensions, and submodules) will be available at Top-Level prefixed by the module name. If top-level references a value not provided in the module, this will be treated as we typically treat undefined values: a compiler error will be issued saying that "Nothing named `<name>` has been defined".

Within the module, top-level values (globals, procedures, breeds, extensions, modules) will not be available. Attempting to use the name of any of these values within the module will result in an error within the module "Nothing named `<name>` has been defined". Values from top-level may be passed as arguments to procedures within the module and returned by procedures from the module.

If the top-level uses links, the module must use the same type of links. If the top-level does not use links, the first module in order of inclusion makes the decision about whether links are created as directed or undirected. Any other modules using the incorrect type of links will raise the same errors at runtime that would have been raised had that link type been declared/used at top-level.

`startup` procedures (if present) will be run sequentially in order of inclusion and followed by the top-level `startup` procedure (if present). 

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
