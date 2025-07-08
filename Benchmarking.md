For benchmarking NetLogo's engine speed, we have a suite of benchmark models in `models/test/benchmarks`.

We also have a framework that runs each of our benchmark models repeatedly, discards the initial results during JIT warmup, and then keeps a running average of the remaining runs, stopping once sufficient data has been gathered for the results to be reliable within a percent or two.  We've been using this for many years now to work on speedups and catch performance regressions.

In order to make a model usable with the benchmarking framework, you add `globals [result]` and a `to benchmark` procedure that does `random-seed` at the beginning (so there's no random variation in the results) and `set result` at the end. Then put the model in `models/test/benchmarks`, with a name ending in ` Benchmark.nlogo`.

The benchmarks can be run either headlessly or in the GUI, both from SBT. Running the benchmarks headlessly is better for measuring engine speed, and running them in the GUI is better for measuring rendering speed and the interplay between the engine and the rendering code.

Here's how to run the benchmarks headlessly:
```
% ./sbt
...
> benchmark
[info] running (fork) org.nlogo.headless.HeadlessBenchmarker
[info] @@@@@@ benchmarking NetLogo 7.0.0-beta2 (July 8, 2025)
[info] @@@@@@ warmup 60 seconds, min 60 seconds, max 300 seconds
[info] @@@@@@ running models/test/benchmarks/Bureaucrats Benchmark.nlogox
[info] (Bureaucrats Benchmark)
[info] 1/2 (mean=4.156, stddev=0.000)
[info] 4/340 (mean=4.040, stddev=0.096)
```
And here's how to run them in the GUI:
```
% ./sbt
...
> benchmarkGUI
[info] running (fork) org.nlogo.app.GUIBenchmarker
[info] @@@@@@ running models/test/benchmarks/Bureaucrats Benchmark.nlogox
[info] (Bureaucrats Benchmark)
[info] 1/2 (mean=4.156, stddev=0.000)
[info] 4/340 (mean=4.040, stddev=0.096)
```

Here "4/340" means that NetLogo is predicting that 340 runs will be necessary to get reliable data.  (Quitting other apps, disconnecting the network, etc., helps keep these numbers down so you get good results faster.)

You can also configure the scripts to use different setup values by running the `HeadlessBenchmarker` class directly with `runMain`. You can add more arguments to `runMain` to specify a time-spent-per-model window of different than the default of min 30 seconds, max 300 seconds (5 minutes). The benchmarks will stop before the time limit if the results so far are statistically computed to be 98% likely to be within 0.5% of the "true" answer, so even with the 5 minute default, with any luck it'll move on to the next model in less than the full 5 minutes. The minimum number is also used as a warmup time, so the 30 second default minimum means each model will take at least 60 seconds: 30 to warm up, 30 to gather data. If you want reliable data I don't recommend using a warmup time of less than 30 seconds. If all you need is rough ballpark figures, `5 5` works OK.

A little progress report is printed every 10 seconds, so you have something to look at, and so you can stop the benchmark if you notice something going wrong. For example, if all of a sudden there is a big jump in the standard deviation, then your computer probably decided to perform some unrelated task in the middle of the benchmark, and now the results are screwed up. (This will result in the statistics code thinking a very large number of runs is needed, which means you'll hit your max time limit, so in the results that model will have "hit time limit" printed next to the final number; this is a sign that the result is probably not accurate.)

Accurate benchmarking is difficult and frustrating. Your results will be more reliable if you quit all other open apps and turn off or unplug your computer's network connection. If you're on Linux or Mac OS X, it's better if you run the headless benchmarks from the console with no GUI processes whatsoever active on the machine at all. On Linux, kill X11. On Mac OS X, kill the window server by logging out, and then from the login screen, press option-down-arrow followed by option-return, then type `>console` for your user name; the GUI will quit and you should get a plain-text login prompt.

### Extensions

Writing benchmarks for an extension works the same as it would for NetLogo. You can either just put the benchmark model in `models/test/benchmarks`, or you can put it in your extension folder and run it with
```
headless/runMain org.nlogo.headless.HeadlessBenchmarker ../../../extension/my-extension/BenchmarkName
```

### Current benchmark results

As of July 8, 2025 (NetLogo 7.0.0-beta2), these are the results of the benchmarking scripts. They were run on an Apple Silicon laptop with an M1 chip, running OSX Sequoia 15.5.

#### Summary

The headless benchmarks took about an hour, and the GUI benchmarks took about three hours. GridWalk Benchmark was a notable outlier in the headless benchmarks, and Wolf Benchmark was a notable outlier in the GUI benchmarks. Both were manually redone, and the more accurate values were substituted in place of the outlier values. It is also worth noting that for Ising Benchmark to run in a reasonable amount of time in the GUI benchmarks, the speed slider had to be manually moved all the way to the right after the test began.

Compared to the same benchmarks run in NetLogo 6.4.0, there was a 1.3% decrease in overall speed for the headless benchmarks, and an 11% increase in speed for the GUI benchmarks. Detailed below are the results for the benchmarks run in NetLogo 7.0.0-beta2.

#### Headless

Model | Mean Time
-- | --
ANN | 0.633
Ants | 1.597
Bureaucrats | 1.214
BZ | 1.904
CA1D | 1.732
Erosion | 1.824
Fire | 0.098
FireBig | 2.7
Flocking | 0.983
GasLabCirc | 2.048
GasLabNew | 1.775
GasLabOld | 1.532
GridWalk | 2.941
Heatbugs | 0.924
ImportWorld | 0.532
Ising | 1.805
Life | 1.753
PrefAttach | 1.119
Team | 1.2
Termites | 1.616
VirusNet | 0.371
Wealth | 1.777
Wolf | 2.093

#### GUI

Model | Mean Time
-- | --
ANN | 0.632
Ants | 27.736
Bureaucrats | 11.505
BZ | 1.904
CA1D | 209.403
Erosion | 9.254
Fire | 3.54
FireBig | 3.495
Flocking | 24.146
GasLabCirc | 3.179
GasLabNew | 594.889
GasLabOld | 23.877
GridWalk | 702.478
Heatbugs | 37.067
ImportWorld | 0.346
Ising | 3.118
Life | 17.51
PrefAttach | 104.931
Team | 245.179
Termites | 1.504
VirusNet | 69.642
Wealth | 84.657
Wolf | 350.026
