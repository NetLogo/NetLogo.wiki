For benchmarking NetLogo's engine speed, we have a suite of benchmark models in `models/test/benchmarks`.

We also have a framework that runs each of our benchmark models repeatedly, discards the initial results during JIT warmup, and then keeps a running average of the remaining runs, stopping once sufficient data has been gathered for the results to be reliable within a percent or two.  We've been using this for many years now to work on speedups and catch performance regressions.

In order to make a model usable with the benchmarking framework, you add `globals [result]` and a `to benchmark` procedure that does `random-seed` at the beginning (so there's no random variation in the results) and `set result` at the end. Then put the model in `models/test/benchmarks`, with a name ending in ` Benchmark.nlogo`.

Here's how to run it:
```
% bin/sbt
[info] Building project NetLogo 5.0RC3 against Scala 2.9.1
[info]    using NetLogo with sbt 0.7.7 and Scala 2.7.7
> run Bureaucrats
[info]    run ...

Multiple main classes detected, select one to run:

 ...
 [6] org.nlogo.headless.HeadlessBenchmarker
 ...

Enter number: 6

[info] @@@@@@ benchmarking NetLogo 5.0RC3 (October 26, 2011)
[info] @@@@@@ warmup 60 seconds, min 60 seconds, max 300 seconds
[info] (Bureaucrats Benchmark)
[info] 1/2 (mean=2.875, stddev=0.000)
[info] 5/114 (mean=2.829, stddev=0.039)
[info] 9/100 (mean=2.825, stddev=0.036)
```

Here "9/100" means that NetLogo is predicting that 100 runs will be necessary to get reliable data.  (Quitting other apps, disconnecting the network, etc., helps keep these numbers down so you get good results faster.)

If you don't supply any arguments to `run`, the entire benchmark suite will run. But actually, if you want to run the whole suite, it's preferable to use the script in `models/bin/benches.scala`. It runs the entire benchmark suite repeatedly, so it's suitable for leaving running overnight.
