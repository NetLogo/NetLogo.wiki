When bugs come up, we try to address them as quickly as possible.
However, our resources are limited and we are often unable to address them as quickly as users would like.
This page is intended to serve as a sort of repository for information about known issues, workarounds, and potential fixes.
We hope this will help users know whether or not their bug has been reported by another user as well as consolidate information about causes and workarounds in one easy-to-access, easy-to-search location.

## NetLogo Won't Start on Mac OS Sierra

* Reported in: [Issue 1302](https://github.com/NetLogo/NetLogo/issues/1302)
* Affects: NetLogo 5.3.1, NetLogo 6.0.1 (unconfirmed)
* Fix Version: 
* Symptoms: NetLogo refuses to open on Mac OS Sierra.
* Additional information: 

We're looking for assistance from you if you've had trouble running NetLogo 6 in Mac OS Sierra. It would be extremely helpful if you could run the following command in the  "Terminal" application and post the output as a comment on [Issue 1302](https://github.com/NetLogo/NetLogo/issues/1302). If you plan to use the workaround below, please run this command FIRST, as running the workaround command will destroy the data this command would provide us. Here is the command:

```
xattr -pl com.apple.quarantine /Applications/NetLogo\ 6.0.1/NetLogo\ 6.0.1.app
```

running it should give you a single line of output (mine looks like "com.apple.quarantine: 01e1;58ac6af2;Firefox;F2E0B1E2-D203-4B05-8DF9-ABA58B52EFEA", yours will have different numbers, letters, and words). Please copy and paste this string into the email you send us.

Now for the workaround! Running the following command in the Terminal will enable users to run NetLogo without turning Gatekeeper completely off. The command is:

```
sudo xattr -dr com.apple.quarantine /Applications/NetLogo\ 6.0.1/NetLogo\ 6.0.1.app
```

Note that if you plan to run NetLogo 3D, HubNet Client, or NetLogo Logging, you may also need to re-run that command once for each of those applications. Additionally, if the workaround is not effective for you, please comment on [Issue 1302](https://github.com/NetLogo/NetLogo/issues/1302) and let us know!

Also note that the above fix only affects NetLogo 6.0.1. If you are trying to fix NetLogo 6.0 (or NetLogo 5.3.1), change "6.0.1" in the above commands to "6.0" (or "5.3.1", respectively).

## Number-too-large causes NullPointerException

* Reported in: [Issue 1277](https://github.com/NetLogo/NetLogo/pull/1277)
* Affects: NetLogo 6.0
* Fix Version: NetLogo 6.0.1
* Symptoms: NetLogo errors displaying a stack trace with the following lines first:
```
java.lang.NullPointerException
at org.nlogo.nvm.StackTraceBuilt.computeRuntimeErrorMessage(EngineException.scala:37)
at org.nlogo.nvm.StackTraceBuilt.computeRuntimeErrorMessage$(EngineException.scala:36)
at org.nlogo.nvm.RuntimePrimitiveException.computeRuntimeErrorMessage(EngineException.scala:51)
```
* Additional information: This happens when the numeric values in a model are out of the numeric range NetLogo is capable of representing. This seems to happen frequently with the `acos` primitive, but could potentially happen with any of the mathematical primitives. This can often be worked around by ensuring that numeric values stay "small enough".

## Certain models get much slower after many ticks

* Reported in: [Issue 1266](https://github.com/NetLogo/NetLogo/pull/1266)
* Affects: NetLogo 6.0
* Fix Version: NetLogo 6.0.1
* Symptoms: A model will start off at normal speed, but slow down as forever buttons run.
* Additional information: The workarounds for this involve ensuring that there are no `let` variables in the scope of functions which are called by forever buttons. The exact rules about which `let`s will and will not cause slowdowns are complicated to elaborate, so we encourage users to upgrade as soon as possible rather than modify their models.

## Editor / Indenter Slowness in very large code tabs

* Reported in: [Issue 1193](https://github.com/NetLogo/NetLogo/issues/1193), [Issue 1290](https://github.com/NetLogo/NetLogo/pull/1290)
* Affects: NetLogo 6.0
* Fix Version: NetLogo 6.0.1
* Symptoms: Models with large amounts of code (> 1000 lines) slow down immensely during navigation and freeze for several seconds during indentation.
* Additional information: While we anticipate a fix in the next release, some models may benefit by moving sections of their code to ".nls" files. Navigating and indenting will always be faster on smaller amounts of code and ".nls" files offer the potential for code re-use between models without needing to copy-paste.

## Slowness Loading Models

* Reported in: [Issue 1325](https://github.com/NetLogo/NetLogo/issues/1325)
* Affects: NetLogo 6.0
* Fix Version: NetLogo 6.0.1
* Symptoms: Certain models (Bird Breeders HubNet seems to be among the worst) load and display their widgets, but may take up to tens of seconds to run their startup procedures or become responsive to user actions.
* Additional information: While long load times are vexing, the behavior of models remains unchanged. If long load times are crippling, it may be faster to choose "New Model" (or use the keyboard shortcut to do the same) between opening large models. 