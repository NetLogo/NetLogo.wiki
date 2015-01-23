We are updating the GoGo extension for use with new HID capable GoGo boards!  Unfortunately, models with the old extension will not work with version of NetLogo 5.2 and upwards as they are.  In order to get your extension working, you should choose one of the following three paths:

# Migrate to GoGoHID (bundled with NetLogo)

## Upgrade your firmware

## Upgrade your model

New primitives:

* "howmany-gogos" reporter: Number
* "led" command: Number
* "motor-clockwise" command: Unit
* "motor-counterclockwise" command: Unit
* "motor-off" command: Unit
* "motor-on" command: Unit
* "motor-set-power" command: Number
* "primitives" reporter: Unit -> List
* "read-all" command: List
* "read-sensor" reporter: Number -> Number
* "read-sensors" reporter: Unit -> List
* "send-bytes" command: List

Old primitives that no longer work:

*  "burst-value" reporter: Number -> Number
*  "close" command: Unit
*  "install" command: Unit
*  "led-off" command: Unit
*  "led-on" command: Unit
*  "open" command: String
*  "open?" reporter: Unit -> boolean
*  "output-port-coast" command: Unit
*  "output-port-off" command: Unit
*  "output-port-on" command: Unit
*  "output-port-reverse" command: Unit
*  "output-port-thatway" command: Unit
*  "output-port-thisway" command: Unit
*  "ping" reporter: Unit -> boolean
*  "ports" reporter: Unit -> list
*  "sensor" reporter: Number -> Number
*  "set-burst-mode" command: List, Number
*  "set-output-port-power" command: Number     
*  "stop-burst-mode" command: Unit

# Migrate your model to GoGo-Serial (bundled with NetLogo) 

Do a simple find and replace from "gogo" to "gogo-serial" in your model.  Note that the following primitives no longer work:

* "burst-value" reporter: Number -> Number
* "set-burst-mode" command: List, Number
* "stop-burst-mode" command: Unit

# Get the old version of the GoGo extension (Not Recommended!)
