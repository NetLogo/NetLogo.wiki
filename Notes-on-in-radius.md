## About this page

This page contains some mid-2017 notes on how we might optimize `in-radius`. Most of the details on here also apply to `in-cone`, but in slightly modified form.

## General structure of `in-radius` algorithm (6.0.1 and earlier)

Ignoring details about world-wrapping, the `in-radius` algorithm follows roughly the following outline

```
def agentset inRadius(startX, startY, sourceSet, radius) =
  LET resultSet be an empty agentset
  FOR each column of patches with x > radius - startX AND x < radius + startX
    FOR each patch in column with y > radius - startY AND y < radius + startY
      IF sourceSet is patch set
        IF patch is within distance radius of startX and startY AND (sourceSet is set of all patches OR sourceSet contains patch)
          ADD patch to resultSet
        END IF
      ELSE
        FOR each turtle on patch
          IF turtle is within distance radius of startX and startY AND (
            sourceSet is set of all turtles OR
            sourceSet is a breeded set and equal to the breed of turtle OR
            sourceSet contains turtle)
            ADD turtle to resultSet
          END IF
        END FOR 
      END IF
    END FOR
  END FOR
  RETURN resultSet
```

## Notes on optimizations made in 6.0.1

Prior to 6.0.1, the check `sourceSet contains patch/turtle` were implemented by looking through each agent in `sourceSet` to determine whether it contained `patch`/`turtle`. This was obviously inefficient. Starting with 6.0.1 this check was replaced by computing a hash set of the agent IDs of all agents in `sourceSet` and comparing that to the id of each `patch`/`turtle` as it was checked, turning a linear-time check into a constant-time check.

### Time calculation 

For the below formulae, the following are used as variables:

* `r` - radius
* `#s` - count of all agents in the source set
* `#t` - count of all turtles within radius

The following are treated as constants:

* `D` - the time taken to compute the distance from the center of the `in-radius` to a given agent
* `P` - the time to fetch a single patch
* `I` - the cost to insert an agent ID into a hash set
* `C` - the cost to determine whether an agent ID is in the hash set
* `Z` - the *average* cost per-agent of iterating through a set to determine whether it contains a specific agent, assuming that an agent has an equal chance of being included or not included.

We can express the speed of `in-radius` with the following

* `in-radius` of all patches: `(2r)^2*(P + D)`
* `in-radius` of all turtles: `(2r)^2*P + #t*D`
* `in-radius` of a breeded turtleset is *approximately* the same as `in-radius` of all turtles
* `in-radius` of a non-breeded patchset (6.0.1): `#s*I + (2r)^2*(P + D + C)`
* `in-radius` of a non-breeded turtleset (6.0.1): `#s*I + (2r)^2*P + #t*(D + C)`
* `in-radius` of a non-breeded patcheset (6.0 and earlier): `(2r)^2*(P + D + #s*Z)`
* `in-radius` of a non-breeded turtleset (6.0 and earlier): `(2r)^2*P + #t*(D + #s*Z)`

The following are relative measures of the constants circa the 6.0.1 release. Note that these reflect living code and it is possible (even likely) that they will change as the code evolves. These are *not* absolute terms and should only be used for comparison with each other.

| Constant | Relative Cost |
|---|---|
| `C` | 1 |
| `Z` | 1 |
| `I` | 2 |
| `D` | 4 |
| `P` | 6 |


## Notes on possible optimizations and their speed consequences

### Speedup Patch Retrieval

Patch retrieval is extremely slow in the current implementation - it takes more time to retrieve a patch from the world than it does to compute the distance between said patch and the starting point. This is because patch retrieval is done using relative offsets and the topology is forced to recompute the location for each patch retrieval. Theoretically, it should be possible to retrieve patches using only radius + 2 array-copies from the world's patch array. Even if we can't hit the theoretical maximum, we could compute the total set of patches from the topology only once and then retrieve all of them in a single go instead of repeatedly recomputing. Optimizing this is the subject of [#1318](https://github.com/NetLogo/NetLogo/issues/1318). This could be done in a minor release.

### Alternative implementations

One alternative to the current implementation is simply to perform the radius calculation on each agent in the `sourceSet`. This tends to be faster in many cases, especially when the world is densely packed and the `sourceSet` is small compared to the total number of turtles. This fix was considered for 6.0.1 but later dropped because it would affect the random order that agents are returned in on later operations (we try to preserve this order between minor releases and only break it in major releases).