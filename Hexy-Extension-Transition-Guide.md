This is a guide for extension authors about how NetLogo internals will be changing in NetLogo hexy (scheduled to be released as NetLogo 6.0).

## Renames

A number of classes have been renamed. The following is a list of top-level, public classes known to have changed. If your extension depended on inner classes or package-private classes, those will not be listed here.

* `api.Token` -> `core.Token`
* `api.Syntax` -> `core.Syntax`
* `api.Instruction` -> `core.Instruction`
* `api.Primitive` -> `core.Primitive`
* `api.Program` -> `core.Program`
* `api.ErrorSource` -> `core.ErrorSource`
* `api.CompilerException` -> `core.CompilerException`
* `api.Nobody` -> `core.Nobody`
* `api.LogoList` -> `core.LogoList`
* `api.I18N` -> `core.I18N`
* `util.MersenneTwisterFast` -> `api.MersenneTwisterFast`
* More renames are likely to be listed in the future...

## Non-Rename Changes

### Removal of `DefaultCommand` and `DefaultReporter`

coming soon!

### `core.AgentKind` replaces `Agent.class` as way to identify agent type

coming soon!

### `world` is no longer a field / method on `AgentSet`, but is available on `Context`

coming soon!

## Added functionality

coming soon!

## Changes to LogoList

coming soon!
