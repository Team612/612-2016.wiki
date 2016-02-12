This subsystem will control the two wheels on the shooter mechanism, which will be used for both ball firing and ball intake.

## Objects:

### CANTalon leftFlywheel

### CANTalon rightFlywheel

BOTH of these talons need to be set to kSpeed mode. 

## Methods:

### setWheelSpeed(float speed)

This method will send the inputted speed value to the Set() method of both CANTalons.(IN RPM)

float getLeftWheelSpeed()

This method will return the speed of the left wheel, using the Get() method of the left CANTalon.

float getRightWheelSpeed()

This method will return the speed of the right wheel, using the Get() method of the right CANTalon.

## Commands:

WheelSet.cpp

Takes a float in the constructor, sends it to setWheelSpeed the command finished once both wheels reach the speed you sent, within 100 RPM. 

FireShooter.cpp (COMMAND GROUP)

Sets the wheels to full speed (using WheelSet), then call ServoPush, then call WheelSet at 0 speed.