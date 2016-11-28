One question / suggestion we receive frequently concerns being able to use NetLogo to do parallel computing or to make NetLogo more parallel. While we're always looking to enhance the performance of NetLogo, we believe expanded parallelism is not feasible within the NetLogo language for a number of reasons, outlined in this page.

## Parallelism is Different From Speed

Many users simply want their models to run faster. We also believe this is important and we work to keep NetLogo fast and efficient. Users can also [alter their models in ways which can improve the speed of the simulation](https://github.com/NetLogo/NetLogo/wiki/Optimizing-NetLogo-Runs). Parallelism is not a guaranteed way to speed up models and there are both [theoretical limits](https://en.wikipedia.org/wiki/Amdahl's_law) as well as practical limits on how much parallelism can speed a sequential process (like running a NetLogo model).

## Run Parallelism Support in BehaviorSpace

Where parallelism helps the most is when you're running entirely independent things. In the case of ABM, that's when you're doing multiple runs for data collection. BehaviorSpace is already fully parallelized.

## NetLogo Runtime not Parallelizable

NetLogo's runtime model isn't naturally parallelizable. The general difficulty is that the runtime is extremely stateful. Most of the information in the model is stored in agents, which have variables written and read many times per tick. Writing parallel algorithms involving large amounts of shared state typically involves choosing between performance and correctness, making it virtually impossible to automatically parallelize models.

It is possible to imagine an agent-based runtime which supports parallelism naturally. Such a runtime would have to impose restrictions on reading and writing values and/or deeply change the semantics of operations like `ask`. It seems that such a language would be so different from NetLogo that it would deserve a different name.

## Adding Parallel Constructs Changes the NetLogo Language

NetLogo's `ask-concurrent`, which simulates concurrent actions, has been deprecated for years and is left in primarily for backwards compatibility. While `ask-concurrent` is a simulation, various real-world models of parallel programming don't map smoothly on to the NetLogo language and runtime:

* The [Fork-Join model](https://en.wikipedia.org/wiki/Fork%E2%80%93join_model) would be difficult to reason about in NetLogo due to the way primitives like `ask` and `with` affect control flow.
* The [Message-passing model](https://en.wikipedia.org/wiki/Message_passing) has promise and there have been efforts to graft it on to NetLogo as an extension. Message-passing typically requires various acting agents to send and receive messages, which would be a very new concept for NetLogo and one that would only be truly useful in a parallel context.
* [Implicit Parallelism](https://en.wikipedia.org/wiki/Implicit_parallelism) would impose severe restrictions on what operations were permitted in NetLogo (or certain sections of a NetLogo model).

## Parallelism and Reproducibility

Parallelism can (and will often) produce "funny" results due to nondeterminism and/or subtle bugs. It's often hard to differentiate and this goes against the NetLogo principle of reproducibility.

## High-Performance Parallelism Isn't Cross-platform

Parallelism is highly sensitive to runtime environment. Increasing the parallelism of NetLogo could make NetLogo run more slowly on certain platforms.