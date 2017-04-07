# Optimization List

This page lists all optimized primitives in NetLogo and includes a summary of which constructs are captured, how they are transformed, and the performance benefits of these transformations.

## Forward 1

* Sample NetLogo Code: `forward 1`, `fd 1`
* Transformation: Changes to an optimized `_fd1` primitive which has 1 hardcoded
* Performance changes: Avoids setting a temporary let variable, skips evaluation of argument

## Sprout with no command block

* Sample NetLogo Code: `sprout 1`, `sprout-wolves 10`
* Transformation: Changes to an optimized `sproutfast` without a command block
* Performance changes: