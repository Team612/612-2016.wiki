# Objects:
LeverServo(channel 1?) -  this is the servo that actually powers the shooterlever. Is makes up the core of this subsystem.

BallDetector(Channel 1?) - this is the sensor(probably Infrared) that will detect if there is a ball in the shooter. 

# ShooterLever.cpp Subsystem Methods:
### :heavy_check_mark: void SetServoPosition(float position)

This sets the servo position on scale from 0 to 1.

Use `Servo::Set()`

### :heavy_check_mark: void SetServoAngle(float angle)

This sets the servo angle in degrees (unknown range)?

use `Servo::SetAngle()`

### :heavy_check_mark: float GetServoPosisiton()

returns servo position from 0 to 1

use `Servo::Get()`

### :heavy_check_mark: float GetServoAngle()

returns servo angle in degrees?

use `Servo::GetAngle()`

# Commands

### ServoNeutral.cpp

Sets the servo to a neutral position for the ball when it is being intaken in to the shooter.

Use SetServo(0.5f?)

### ServoClamp.cpp

Sets the servo to a downward position where it will clamp down on the ball in order to hold it into the shooter.

Use SetServo(0.0f?)

### ServoPush.cpp

Set the servo to an upward position where it will push the ball into the shooter wheels in order to shoot.

SPECIAL NOTE: this command should only last for about a half second before ending. 

Use SetServo(1.0f?) for 0.5 seconds(using a Timer object).

### AutoServo.cpp

This should eventually be the default command for the ShooterLever Subsystem. It will do two primary things. Keep the lever in the neutral position while there is no ball in the shooter, and then set the lever to the clamp position when a ball is detected in the shooter by the balldetector sensor. When the shooter is fired, this command will be interrupted and SetPush() will be called in order to push the ball into the shooter wheels. After this occurs, the SetPush command will end and the default command (this) will resume. 