## Subsystem Methods:

### :heavy_check_mark:  SetTankDrive(float leftPower, float rightPower)
This method is simply a subsystem wrapper for the RobotDrive::TankDrive method. 
### :heavy_check_mark: SetArcadeDrive(float movePower, float rotatePower)
This method is simply a subsystem wrapper for the RobotDrive::ArcadeDrive method.
### :heavy_check_mark: SetManualDrive(float outputPower, float curveSharpness)
This method is simply a subsystem wrapper for the RobotDrive::Drive method. 

## Commands:

### :x: DriveJoystick.cpp

This command gets two axis inputs from the left and right y-axis of the driver controller in OI, then adds a dead-zone (if axis value is within 0.1 of 0, make it 0). Finally, it sends this value to the SetTankDrive method of the drivetrain subsystem. When it ends, or is interrupted, set SetTankDrive to 0, 0 to stop the robot. Also add a check using the Joystick::GetIsXbox method to change the y value axis if the controller is a joystick vs an xbox gamepad. 

### :heavy_check_mark:  DriveSet.cpp

This command takes two float values in the constructor, and then sends those values repeatedly into the SetManualDrive Method of Drivetrain.

### :x: DriveToDefense.cpp

For Right now, just have this command drive the robot straight forward using the SetManualDrive method for 2 seconds at .5 power. You will need to use a timer. 
