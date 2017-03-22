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
            sourceSet is a breeded set and equal to the breed of the turtle OR
            sourceSet contains the turtle)
            ADD turtle to resultSet
          END IF
        END FOR 
      END IF
    END FOR
  END FOR
  RETURN resultSet
```

## Notes on optimizations made in 6.0.1

## Notes on possible optimizations and their speed consequences