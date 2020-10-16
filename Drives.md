## Overview
This utility library includes two prewritten drive classes, `ArcadeDrive` and `TankDrive`, both of which are located under the `frc.team967.drives` package.  These both provide support for lookup tables as well as the ability to run the drive off of raw joystick inputs.  This allows for flexible tuning of the drives to meet whatever sensitivity is necessary for successful robot operation.

## Examples
Let's assume we have a standard drivetrain with two gearboxes, one on each side.  We will also be using two SparkMAX controllers per side, for a total of 4.  The left side will be driven by ids 0 and 1, and the right will be driven by ids 2 and 3.  This example will use an arcade control scheme, but it can be easily swapped for tank with a few lines changed.
```java
// in your drive subsystem
private ArcadeDrive drive;

public DriveSubsystem() {
    MotorController leftMaster = new SparkMaxBrushless967(0);
    MotorController leftSlave = new SparkMaxBrushless967(1);
    MotorController rightMaster = new SparkMaxBrushless967(2);
    MotorController rightSlave = new SparkMaxBrushless967(3);

    try {
        // the motor controllers at index 0 of each array are considered masters, all subsequent controllers are considered slaves
        drive = new ArcadeDrive(new MotorController[] {leftMaster, leftSlave}, new MotorController[] {rightMaster, rightSlave});
    } catch (MotorTypeMismatchException e) {
        DriverStation.reportError(e.getMessage(), e.getStackTrace());
    }
}

@Override
public void periodic() {
    double x, y;
    // get x and y as axis values from your controller - this is using a preinitialized XBoxController
    x = driverController.getRightStickX();
    y = driverController.getLeftStickY();

    drive.arcadeDrive(x, y);
}
```

Now let's say that we want to use a lookup table for better driver control.  This involves very little in the way of code change.
```java
// in your drive subsystem
private ArcadeDrive drive;

private double[] lookup; // this should be a double array of at least 100 values, any less and errors can occur

public DriveSubsystem() {
    MotorController leftMaster = new SparkMaxBrushless967(0);
    MotorController leftSlave = new SparkMaxBrushless967(1);
    MotorController rightMaster = new SparkMaxBrushless967(2);
    MotorController rightSlave = new SparkMaxBrushless967(3);

    try {
        // the motor controllers at index 0 of each array are considered masters, all subsequent controllers are considered slaves
        drive = new ArcadeDrive(new MotorController[] {leftMaster, leftSlave}, new MotorController[] {rightMaster, rightSlave});

        drive.setLookup(lookup); // these are the only two lines that need to change
        drive.enableLookup();    // you'll need to create a lookup table on your own, check out the generator included in this library
    } catch (MotorTypeMismatchException e) {
        DriverStation.reportError(e.getMessage(), e.getStackTrace());
    }
}

@Override
public void periodic() {
    double x, y;
    // get x and y as axis values from your controller - this is using a preinitialized XBoxController
    x = driverController.getRightStickX();
    y = driverController.getLeftStickY();

    drive.arcadeDrive(x, y);
}
```

Lookup tables are reasonably easy to generate.  A simple one can be created using the included generator.