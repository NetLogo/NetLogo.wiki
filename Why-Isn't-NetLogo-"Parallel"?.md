One question / suggestion we receive frequently concerns being able to use NetLogo to do parallel computing or to make NetLogo more parallel. While we're always looking to enhance the performance of NetLogo, we believe expanded parallelism is not feasible within the NetLogo language for a number of reasons, outlined in this page.

## Parallelism is Different From Speed

Most people simply want their models to run faster. Parallelism may or may not solve that problem

## Run Parallelism Support in BehaviorSpace

Where parallelism helps the most is when you're running entirely independent things. In the case of ABM, that's when you're doing multiple runs for data collection. BehaviorSpace is already fully parallelized.

## NetLogo Has No Parallel Concepts

NetLogo's conceptual model isn't naturally parallelizable. It would really be better to start with a separate language with a different mental model which naturally supported parallelism.

## Adding Parallel Constructs Changes the NetLogo Language

Parallelism either dramatically changes the language semantics or introduces severe restrictions on what constructs are "safely" parallel

## High-Performance Parallelism Isn't Cross-platform

Parallelism is highly sensitive to runtime environment. Increasing the parallelism of NetLogo could make NetLogo run more slowly on certain platforms.

# Parallelism and Reproducibility

Parallelism can (and will often) produce "funny" results due to nondeterminism and/or subtle bugs. It's often hard to differentiate and this goes against the NetLogo principle of reproducibility.
