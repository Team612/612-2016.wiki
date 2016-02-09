Subsystem info: there are actually two gearboxes on the robot, one for each side of the drivetrain. Each gearbox has two gears, and those gears are switched between by using two servo's, one per gearbox. The entire goal of this subsystem is to move the servos to the correct positions in order to Shift the gearbox and cause the robot to shift gears. Both Servos should ALWAYS be set to the same value.

### Objects:

ShifterServo1 - This will be in the shifter for the left side of the robot. (PWM channel 0)

ShifterServo2 - This will be for the shifter for the right side of the robot. (PWM channel 1)

### Methods:

setShifter(float shiftpower)

This method sets the shiftpower value to whatever you put in(ie use the Set() method in Servo). Make sure you set both ShifterServo2 and 1 when doing this. 

float getShifter()

This method uses the Get() method to find the position of both of the shifter servos and then returns the average value they are at. 

### Commands:

highGear.cpp

calls setShifter(1.0f); in the initialize method. Then Ends

lowGear.cpp

calls setShifter(0.0f); in the initialize method. Then Ends
