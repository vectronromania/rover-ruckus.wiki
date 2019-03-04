# Package

The drivetrain package contains the two main categories of drivetrains(Autonomous and HumanControlled) and the _controller_ packages which defines the basic behaviour of drivetrains and some already-written behaviours.

# AutonomousDrivetrain

This type of drivetrain is used during the Autonomous period, giving the user the possibility of moving the robot either using a specific number of ticks or by setting a general speed for the robot.

# HumanControlledDrivetrain

This type of drivetrain is used during the TeleOp period and is controller using a gamepad.

## Examples

1. Initialization
```java
super.drivetrain = new HumanControlledDrivetrain(WheelBase.MECANUM);
```

2. Control
```java
super.drivetrain.drive(gamepad1);
```