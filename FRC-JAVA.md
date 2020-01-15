##  Library Install
1. Download the latest release https://github.com/LetsBuildRockets/ToF-CAN/releases
2. Extract into project folder next to other packages (project > src > java)
Your project should then look something like this:
```
exampleproject
├───.gradle
│   └───...
├───.settings
├───.vscode
├───.wpilib
├───bin
│   └───...
├───build
│   └───...
├───gradle
│   └───...
├───src
│   └───main
│       ├───deploy
│       └───java
│           ├───frc
│           │   └───robot
│           |       └───...
│           └───org
│               └───letsbuildrockets
│                   └───libs
│                       └───...
└───vendordeps
```
Now just import the TimeOfFlightSensor class and you're good to go!
```js
import org.letsbuildrockets.libs.TimeOfFlightSensor;
```

## TimeOfFlightSensor Methods
### Constructor
Parameters:
* int ID

Returns:
* TimeOfFlightSensor 

The TimeOfFlightSensor constructor initializes a new TimeOfFlightSensor object to communicate with a ToF sensor. The ID parameter must match the hardware ID on the sticker on the front of the ToF sensor.
```js
//Example:
package frc.robot;

import org.letsbuildrockets.libs.TimeOfFlightSensor;
import edu.wpi.first.wpilibj.TimedRobot;

public class Robot extends TimedRobot {
  private TimeOfFlightSensor tofsensor;

  @Override
  public void robotInit() {
    tofsensor = new TimeOfFlightSensor(0x621);
  }

}
```
### inRange
Parameters:
* void

Returns:
* boolean

This method reports if the ToF sensor is detecting something in range of the sensor. It should **ALWAYS** be used to handle and out of range error before calling getDistance().

```js
//Example:
if(tofsensor.inRange()) {
      System.out.println("distance: " + tofsensor.getDistance()+ " " + tofsensor.getError());
    } else {
      System.out.println("out of range");
    }
```
### getDistance
Parameters:
* void

Returns:
* int

The getDistance method returns the distance detected by the ToF sensor in millimeters.

### setHardwareCANAddress
Parameters:
* int newID

Returns:
* void

This method programs a new hardware address onto the ToF sensor. Once you send this command, you will be unable to communicate with the sensor until you reinitialize with the correct hardware ID. This command is typically used just once, if you need to, for some reason, change the default hardware ID that the ToF sensor comes with. Note, the hardware ID will no longer match the hardware ID on the sticker, so be sure to relabel your sensor. The newID must be greater than, or equal to 0x0620 and less than or equal to 0x0FFF.
```js
//Example:
setHarwareCANAddress(0x0623);
```

