When bugs come up, we try to address them as quickly as possible.
However, our resources are limited and we are often unable to address them as quickly as users would like.
This page is intended to serve as a sort of repository for information about known issues, workarounds, and potential fixes.
We hope this will help users know whether or not their bug has been reported by another user as well as consolidate information about causes and workarounds in one easy-to-access, easy-to-search location.

## NetLogo Won't Start on Mac OS Sierra

* Reported in: [Issue 1302](https://github.com/NetLogo/NetLogo/issues/1302)
* Affects: NetLogo 5.3.1, NetLogo 6, NetLogo 6.0.1
* Fix Version: NetLogo 6.0.2 (attempted)
* Symptoms: NetLogo refuses to open on Mac OS Sierra.
* Additional information: 

**Update:** We're making changes to our build process in 6.0.2 which we hope will fix this issue. If you experience this issue in 6.0.2, *please* post as soon as possible on [Issue 1302](https://github.com/NetLogo/NetLogo/issues/1302) so we can continue looking into how to address this issue.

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

Also note that the above fix only affects NetLogo 6.0.1. If you are trying to fix NetLogo 6.0 (or 5.3.1, or 6.0.2), change "6.0.1" in the above commands to "6.0" (or "5.3.1", or "6.0.2" respectively).

## NetLogo won't start on Ubuntu 16 (and various other Linux systems)

* Reported in: [Issue 1427](https://github.com/NetLogo/NetLogo/issues/1427)
* Affects: NetLogo 6.0.1 (Confirmed), NetLogo 5.3-6.0 (Likely)
* Fix Version: N/A
* Symptoms: NetLogo crashes immediately upon startup. The crash may report SIGSEGV (segmentation fault) and/or trigger a core dump. This crash starts happening *after* an update and after June 20, 2017
* Additional Information:

This seems to have been caused by a security-related kernel update which has some incompatibilities with the bundled version of Java that we include with NetLogo. We are waiting for more information from Debian, Ubuntu, and/or Oracle before attempting to fix this problem, as it doesn't originate in NetLogo's code. In the meantime, affected users may work around the issue by installing Java 8 (Oracle Java recommended, but OpenJDK will most likely work as well) and taking the following steps to make a launcher script:

  * Copy the `netlogo-headless.sh` file to `netlogo-gui.sh`
  * Edit the copied file replacing `org.nlogo.headless.Main` with `org.nlogo.app.App`. Note that using this launcher requires having the java executable on your path.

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

## HubNet Interface Import makes HubNet Client Editor Non-Functional

* Reported in: [Issue 1145](https://github.com/NetLogo/NetLogo/issues/1145)
* Affects: NetLogo 5.3.1-6.0.2
* Fix Version:
* Symptoms: After using "Import > Import HubNet Client Interface...", the HubNet client editor can perform some operations on the widget (repositioning for instance) but cannot perform others (like editing).
* Additional information: It is possible to workaround this by saving the model, opening a different model (or a new model), then reopening the saved model.

## NetLogo freezes on 41st Command Center entry

* Affects: NetLogo 5.3.1-6.0.2
* Fix Version: Next release of NetLogo
* Symptoms: On entering the 41st unique command in the command center, NetLogo will become unresponsive and have to be terminated. Halt doesn't work to stop the problem.
* Additional information: Users are advised to save / restart frequently when working extensively with the command center. Note that clicking the "Down Arrow" to the right of the command center and choosing "Clear History" will reset the history. By clearing history before the 41st entry, this problem can be effectively worked around.