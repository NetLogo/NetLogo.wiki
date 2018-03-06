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

## Forward less than 1

* Sample NetLogo Code: forward 0
* Transformation: Changes to an optimized _jump which causes turtle to not move at all
* Performance changes:

## HatchFast

* Sample Netlogo Code: hatch 1 [ lt 45 fd 1 ], hatch-sheep 1
* Transformation: Changes to an optimized hatchfast without a command block
* Performance Changes:

## Create Turtle

* Sample Netlogo Code: crt 2
* Transformation: Changes to an optimized crtfast without a command block
* Performance Changes:

## Create Ordered Turtles

Sample Netlogo Code: cro 100
Transformation: Changes to an optimized crofast without a command block
* Performance Changes:

## Patch at

* Sample Netlogo Code: ask patch-at 1 -1 [ set pcolor green ]
* Transformation: Changes coordinate values to a constant double instead of a patch class
* Performance Changes:

## With

* Sample Netlogo Code: count patches [with pcolor = red]
* Transformation: changes by checking against just one of x/y coordinate of the patch 
* Performance Changes:

## One-of with

* Sample Netlogo Code: show one-of turtles [with color = red]
* Transformation: Changes to an optimized oneofwith that takes in all parameters at once
* Performance Changes:

## Nsum

* Sample Netlogo Code: show sum [energy] of turtles
* Transformation: Changes sum to an optimized nsum that replaces patch with the variable number of the patch when the patch is on an edge.
* Performance Changes:

## Nsum4

* Sample Netlogo Code: show sum [energy] of turtles
* Transformation: changes sum to an optimized nsum4 that replaces patch with the variable number of the patch when a patch has 4 neighboring patches
* Performance Changes:

## Count with

* Sample Netlogo Code: count patches [with pcolor = red]
* Transformation: Changes to an optimized countwith that avoids calling with and count separately
* Performance Changes:

## Other with

* Sample Netlogo Code: count other turtles-here [with color = red]
* Transformation: Changes to an optimized otherwith that avoids calling other then with (or vis versa) 
* Performance Changes:

## With other

* Sample Netlogo Code: create-links-with other turtles
* Transformation: Changes to an optimized withother that takes in parameters all at once
* Performance Changes:

## Any other

* Sample Netlogo Code: while [any? other turtles-here]
* Transformation: Changes to an optimized anyother that avoids calling other and then any, and instead calls everything at once
* Performance Changes:

## Any other with

* Sample Netlogo Code: any? other turtles-here with [color = red]
* Transformation: Changes to an optimized anyotherwith that avoids calling each of any other and with separately
* Performance Changes:

## Count other

* Sample Netlogo Code: count other turtles-here
* Transformation: Changes to an optimized count other that avoids calling count and other separately
* Performance Changes:

## Count other with
* Sample Netlogo Code: count other turtles-here with [color = red]
* Transformation: Changes to an optimized countotherwith that avoids calling each of the functions separately
* Performance Changes:

## AnyWith1:

* Sample Netlogo Code: if any? turtles with [color = red]
* Transformation: Changes to an optimized anywith1 that avoids calling any and with separately
* Performance Changes:

## AnyWith2:

* Sample Netlogo Code: if [count other turtles-here [with color = red]] != 5
* Transformation: Changes to an optimized anywith2 that avoids calling != operator and countwith separately
* Performance Changes:

## AnyWith3: 
* Sample Netlogo Code: if [count other turtles-here [with color = red]] > 5
* Transformation: Changes to an optimized anywith3 that avoids calling > operator and countwith separately
* Performance Changes:

## AnyWith4:

* Sample Netlogo Code: if [count other turtles-here [with color = red]] < 5
* Transformation: Changes to an optimized anywith4 that avoids calling < operator and countwith separately
* Performance Changes:

## AnyWith5:

* Sample Netlogo Code: if [count other turtles-here [with color = red]] = 5
* Transformation: Changes to an optimized anywith5 that avoids calling = operator and count with separately
* Performance Changes:

## Patch Variable

* Sample Netlogo Code: pd repeat 36 [ fd 1 rt 10 ]
* Transformation: Changes to an optimized patchvariabledouble that uses the variable number of the patch instead of the patch itself
* Performance Changes:

## Turtle Variable

* Sample Netlogo Code: show turtle 51
*Transformation: Changes to an optimized turtlevariabledouble that uses the variable number of the turtle instead of the turtle itself
* Performance Changes:

## RandomConst:

* Sample Netlogo Code: setxy random-xcor random-ycor
* Transformation: Changes to an optimized randomconst that uses a randjmconst primitive instead of a constdouble 
* Performance Changes:
