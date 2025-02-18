## Next generation of modeling commons
NetLogo has a "modeling commons" where people can upload NetLogo models to share with community and discuss (https://modelingcommons.org/). It is very out of date and we are making a clean-house successor to it. For this project, the GSoC contributor would work with a mentor on a full-stack web development project implement features for the next-generation modeling commons. 

## NetLogo module system
NetLogo currently has an extension system, but extensions must be written in Scala/Javascript. NetLogo needs a proper module system so that users and write and share modules/libraries written in NetLogo code itself. This project would involve working to build such a system. 

## NetLogo Web in Rust/WASM project
NetLogo Web is currently implemented in Javascript and has significant performance limitations compared to the desktop version. We produced a  proof-of-concept reimplementation of a subset of the NetLogo language in Rust/WASM, which produced vastly faster code. This project would involve expanding that proof-of-concept to reimplement more parts of the NetLogo Web engine in Rust/WASM.

## Enhancements to NetLogo Web
[NetLogo Web](https://www.netlogoweb.org/) is the browser based version of NetLogo. There are still various ways it is not as fully featured as the desktop version. Some examples of things currently absent from NetLogo Web are: the 3D view, BehaviorSpace (an automated tool for gathering batch data from running a simulation many times with different parameters), the color picker, the shapes editor, agent inspection windows, and an extensions manager. This project would entail further enhancing NetLogo Web to bring it closer to feature parity with the desktop version of NetLogo. 

## System Dynamics modernization and expansion
NetLogo is primarily an agent-based modeling language, but there is also a simple System Dynamics modeler built in. This allows for hybrid models that use agent-based modeling at once scale and System Dynamics at another. Currently, the NetLogo System Dynamics modeler lacks important features for advanced System Dynamics modeling, such as dimensional consistency checks. This project would involve enhancing the System Dynamics modeler and perhaps porting it to NetLogo Web. 
