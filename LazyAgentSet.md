## LazyAgentSet

LazyAgentSet is a lazy implementation of NetLogo's AgentSet. It keeps track of others and withs called on it, and lazily filters them out when needed. It would potentially replace the current system of essentially hard-coding specific optimizations for compounded filter cases [(e.g. otherwith, countotherwith, etc)](https://github.com/NetLogo/NetLogo/issues/679)  

## [Benchmarks](https://goo.gl/An2MwQ)