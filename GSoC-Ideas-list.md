## Next generation of modeling commons
NetLogo has a "modeling commons" where people can upload NetLogo models to share with community and discuss (https://modelingcommons.org/). It is very out of date and needs to be rebuilt. For this project, the GSoC contributor would work with a mentor on a full-stack web development project project to contribute to part of the next generation modeling commons. 

## NetLogo in Rust/WASM project
NetLogo is currently implemented in two code bases for the desktop and web versions. The desktop version is written in Scala and the web version in Javascript. We are exploring rewriting the core engine in Rust/Web Assembly to be able to have a single code base that is performant and can run both natively and in a web browser. In this project, the GSoC contributor would work on parts of this project. 

## Enhancements to NetLogo Web
[NetLogo Web](https://www.netlogoweb.org/) is the browser based version of NetLogo. There are still various ways it is not as fully featured as the desktop version. This project would entail further enhancing NetLogo Web to bring to feature parity with the desktop version of NetLogo. 

## System Dynamics modernization and expansion
NetLogo is primarily an agent-based modeling language, but there is also a simple System Dynamics modeler built in. This allows for hybrid models that use agent-based modeling at once scale and System Dynamics at another. Currently, the NetLogo System Dynamics modeler lacks important features for advanced System Dynamics modeling, such as dimensional consistency checks. This project would involve enhancing the System Dynamics modeler and perhaps porting it to NetLogo Web. 