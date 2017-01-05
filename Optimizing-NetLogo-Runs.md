## General Best Practices

See [this paper](http://jasss.soc.surrey.ac.uk/20/1/3.html) for an overview of techniques which can improve model speed substantially.

## NetLogo Memory Usage

An important first step in figuring out how to optimize your model is to estimate how much memory your model should consume. For the purposes of this page, let's assume that we're working in NetLogo 2D, version 5.3 (NetLogo 3D would give different, larger numbers). A standard Turtle in NetLogo takes 121 bytes of memory, and holds on to ("retains" in JVM parlance) another 316 bytes for a total "retained size" of 437 bytes. Similarly, we can obtain these numbers for each agent type:

| agent | size |
|-------|------|
| turtle | 461 |
| patch | 417-433 |
| link | 325 |

Plus for each agent variable, we add 8 bytes to the retained size. Note that 8 bytes is a minimum. If long strings or lists are stored in an agent variable, that number will grow considerably. So we can use these numbers to obtain the expected amount of memory for a given type of agent using the following formula:

```
agent-memory = (<empty-agent-size> + (8 * <number-of-agent-variables>)) * <total-count-of-agents> 
```

Once we've calculated the formula for each agent type, we can obtain the expected amount of memory for the model.
On top of *that* number, we add another 16 MB, as that's the memory size of NetLogo with no agents. So the total formula is:

```
total-model-memory = sum of agent-memory for each agent-type + 16 MB
```

Once we've figured out the expected amount of memory, we have two ways of trying to get the model running better. The first is to shrink the amount of memory used by the model (see "Tuning the NetLogo Model"), the second is to tune the JVM to make the model run more quickly (see "Tuning the JVM").

## Tuning the NetLogo Model

Tuning the NetLogo model is largely about removing unused agents and variables. You can audit your NetLogo code and see whether any of the agent variables are unused and can be removed. Remember that for every turtle variable you remove you can see a savings of 8 bytes of RAM per agent.

If your turtles don't interact with patches, you can resize the world to be a single patch, which can save a small amount of memory for a standard-sized world, but quite a lot of memory for worlds that have gotten large (but don't need to stay large). Patches are not automatically disposed by NetLogo if not used, so removing as many as possible can be helpful in lowering NetLogo's footprint.

Although it will not reduce the amount of memory your model uses, you may find that changing strings passed to `run` and `runresult` to tasks will increase the performance of your model.

Additionally, if you are running NetLogo using an outside tool (such as R or Mathematica) you may find you can substantially reduce total memory usage on your computer by running NetLogo directly. Depending on your needs, it is probably possible to get data about your model for later analysis in these tools using BehaviorSpace or `export-world` to write the relevant data to a CSV file.

## Tuning the JVM

Tuning the JVM is a bit more difficult and will require some experimentation to be effective. To start with, use NetLogo 5.3 as it comes bundled with the Java 8 JVM, which is much better at managing memory than the Java 6 JVM with which prior versions were distributed. You will also want to use the 64-bit version of NetLogo if running on Windows as 32-bit applications cannot make use of all available RAM if you have more than 4GB installed.

The first step in JVM-tuning is usually to increase the amount of memory available to NetLogo; the process for doing this [is described in the FAQ](http://ccl.northwestern.edu/netlogo/docs/faq.html#howbig). This section also describes the location of the configuration file, as well as where java flags are located within the file.

Using the amount of memory calculated in "NetLogo Memory Usage", you can provide the JVM option `-Xms<amount of memory>` to help speed up your model by telling Java to preallocate as much heap space as you will need. This flag looks like `-Xms2048m` or `-Xms2g` (use the suffix appropriate to the size of memory needed).

If agents in your model appear and die throughout the lifetime of the model, it *may* be beneficial to consider changing the JVM's garbage-collection algorithm using JVM Options. The [Oracle documentation](http://docs.oracle.com/javase/8/docs/technotes/guides/vm/gc-ergonomics.html) provides guidance about GC tuning. 