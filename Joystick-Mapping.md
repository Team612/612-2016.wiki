# First, here is the mapping for the Xbox controller we will be using for the robot:

### Buttons
01: A (green/bottom)

02: B (red/right)

03: X (blue/left)

04: Y (yellow/top)

05: Left Bumper (L1)

06: Right Bumper (R1)

07: Back (left)

08: Start (right)

09: Left Joystick Click

10: Right Joystick Click

### Axes
00: Left Joystick X: -left, +right

01: Left Joystick Y: -up, +down

02: Left Trigger: 0 at rest, +pressed

03: Right Trigger: 0 at rest, +pressed

04: Right Joystick X: -left, +right

05: Right Joystick Y: -up, +down

06: DPad:

  7   0   1
    \ | /
6 - (-01) - 2
    / | \
  5   4   3

### Notes
DPad Y is not usable
The xbox controller uses 8 axes: 2 for each joystick, 2 for the dpad, and 1 for each trigger. The FRC protocol (as of the 2013 season) and WPILib only support 6 axes, so the driver station software combines the two triggers and drops the dpad y axis.
Xbox controllers, despite using USB, are not standard USB gamepads. They use a custom protocol, and as such require special drivers. Different drivers implement things differently, which caused me confusion earlier (the Linux driver placed guide button between 8 and 9 while the Windows driver ignored it entirely). As such, the guide button (as far as I currently know) is not usable either.
Something fun: the xbox controller protocol also allows you to control the 4-LED ring around the guide button, and the Linux driver exposes this through /sys/class/leds/xpad<n>. It is possible to change which LEDs are lit up in Linux.

## Button Mappings

### DRIVER CONTROLLER (Xbox):

LT: While held, reverse robot.

LB: When pressed,low gear.

RB: When pressed, high gear.

Left Stick: Left Tank control.

Right Stick: Right Tank control.

D-pad up: arm up.

D-pad down: arm down.

### GUNNER CONTROLLER (xbox):

RT: Shooter wheels pushing out.

LT: Shooter wheels pulling in (Intake).

LB: ServoPush.

RB: ServoClamp.

Right Stick: Shooter Rotation.

A-Button: fire ball (not written yet).

### DEFAULT COMMANDS:

Drivetrain: DriveJoystick

Arm: ArmMove

Shifter: none.

ShooterLever: AutoServo

ShooterRotation: ShooterJoystick

ShooterWheels: none.