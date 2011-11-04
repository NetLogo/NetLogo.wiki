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

### Benchmarking

The recommended way to get accurate benchmark results is to run the benchmarks in headless mode from the command line. (The benchmark numbers with graphics on are rarely useful, and having the GUI open will tend to throw off the results even if you freeze the view.)

To run benchmarks, you'll need to have the version you want to benchmark checked out from Subversion. You can benchmark the current trunk, or check out a previous version with a command like:
{{{
svn co svn+ssh://monk.ccl.northwestern.edu/srv/svnrepos/netlogo/tags/4.1pre8 netlogo.41pre8
}}}
Then run the benchmark suite with:
{{{
make bench
}}}
You can benchmark just one of the benchmark models with e.g.:
{{{
make bench ARGS="Ants"
}}}
If you want to specify a time-spent-per-model window of different than the default of min 30 seconds, max 300 seconds (5 minutes), you can do so:
{{{
make bench ARGS="10 30"
make bench ARGS="Ants 10 30"
}}}
The benchmarks will stop before the time limit if the results so far are statistically computed to be 98% likely to be within 0.5% of the "true" answer, so even with the 5 minute default, with any luck it'll move on to the next model in less than the full 5 minutes.

The minimum number is also used as a warmup time, so the 30 second default minimum means each model will take at least 60 seconds: 30 to warm up, 30 to gather data.

If you want reliable data I don't recommend using a warmup time of less than 30 seconds. If all you need is rough ballpark figures, "5 5" works OK.

A little progress report is printed every 10 seconds, so you have something to look at, and so you can stop the benchmark if you notice something going wrong. For example, if all of a sudden there is a big jump in the standard deviation, then your computer probably decided to perform some unrelated task in the middle of the benchmark, and now the results are screwed up. (This will result in the statistics code thinking a very large number of runs is needed, which means you'll hit your max time limit, so in the results that model will have "hit time limit" printed next to the final number; this is a sign that the result is probably not accurate.)

The Makefile saves just the results, without the progress reports, to tmp/bench.txt for easy retrieval.

Accurate benchmarking is difficult and frustrating. Your results will be more reliable if you quit all other open apps and turn off or unplug your computer's network connection. If you're on Linux or Mac OS X, it's better if you run the benchmarks from the console with no GUI processes whatsoever active on the machine at all. On Linux, kill X11. On Mac OS X, kill the window server by logging out, and then from the login screen, press option-down-arrow followed by option-return, then type `>console` for your user name; the GUI will quit and you should get a plain-text login prompt.

Again, running benchmarks in the GUI isn't recommended if you want accurate numbers, but sometimes it's informally useful to get a ballpark figure when running in the GUI, so a primitive exists for that purpose. It takes a time limit argument in seconds.
 * `__bench`: load the model first, then do e.g. `__bench 30 300` or `__bench 10 30`
