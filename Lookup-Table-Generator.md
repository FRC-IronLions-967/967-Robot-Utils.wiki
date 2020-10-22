## Overview
The `LookupGenerator` class in the `frc.team967.values` package provides a convenient way to generate lookup tables for use in things such as drives.  It currently supports two ways to generate lookup tables, specified in the `LookupType` enum as `DOUBLE_LINEAR` and `QUADRATIC`.  Both require a deadband, which determines the number of elements in the lookup table that will be 0.0, and a minimum motor power, which is what the first non-zero element will be set to.  This is because motors will often not turn at powers below 2-5%, so generating values in the table below those numbers only serves to extend the dead range on the joysticks.  The `DOUBLE_LINEAR` mode also requires two additional inputs, a low end cutoff, which is the stick position at which it will switch to the second line, and a mid power, which is the power to be used at the low end cutoff.  Graphs of the two are shown below:

![Graph of the two functions](C:\Users\vikin\OneDrive\Pictures)

## Examples
Let's say we want a quadratic lookup table for a drive train that uses a deadband of 0.1 (10% of the stick) and a minimum motor power of 0.05 (5% of the motor's max power).  The code would be written as follows:
```java
private double[] lookupTable;

public DriveSubsystem() {
    LookupGenerator generator = new LookupGenerator(0.1, 0.05); // constructor is deadband, minPower
    generator.calcLookup(LookupType.QUADRATIC);
    lookupTable = generator.getLookupTable();

    // initialize motor controllers and other necessary features here
    MotorController right = new TalonSRX967(0);
    MotorController left = new TalonSRX967(1);
}

// l and r are the stick inputs from the joystick
public void tankDrive(double l, double r) {

    // we have to multiply the stick inputs by 100 to index the array
    // because there are 101 elements in the array, this we need to scale the stick value which is between 0.0 and 1.0 to between 0 and 100

    double lPower = (l > 0) ? lookupTable[(int) l * 100] : -lookupTable[(int) l * 100];
    double rPower = (r > 0) ? lookupTable[(int) r * 100] : -lookupTable[(int) r * 100];

    left.setPower(lPower);
    right.setPower(rPower);
}
```