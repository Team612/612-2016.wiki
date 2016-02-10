This subsystem will control the motor on the mechanism that rotates the shooter from intake position to firing position.

### Objects:

CANTalon shooterRotateMotor(3) - this motor is the motor that controls the shooter arm. The shooter arm can rotate between -20 to 140 degress. At -20 degrees, it is able to intake balls by rotating the shooterwheels inward, and it is able to shoot from either side of the bot by rotating to either side. 

### Methods:

setShooter(float position)

This method calls the CANTalon Set() command with the value provided. 

float getShooter()

This method calls the CANTalon Get() command and returns the value.

setShooterMode(ControlMode mode)

this method will call the CANTalon SetControlMode (ControlMode mode).

### Commands:

ShooterJoystick.cpp

First, in the initialize method, do setShooterMode(kPercentVbus)

This command checks to see if the current gunner joystick is an xbox controller, then if it is use the left thumbstick Y axis, otherwise use GetY(). Send this value to the setShooter() method. 

ShooterPosition.cpp

First, in the initialize method, do setShooterMode(kPosition)

This command takes a position value in the constructor, and then sends it to setShooter(). It then ends immediately.