## Overview
CTRE's Talon SRX and Victor SPX, as well as RevRobotics' SparkMAX have had wrapper classes created which all implement the `MotorController` interface, which allows for easy creation of custom drive trains regardless of motor trains.  As of this writing, the `MotorController` interface contains only three methods, but more will likely be added in the future.

## Classes
In the `frc.team967.motors` package, there are the classes for each of the controller types, TalonSRX967, VictorSPX967, and SparkMaxBruchless967.  There is also an enum, `MotorTypes`, that contains all of the types of controllers that classes such as the TankDrive and ArcadeDrive classes will recognize.

## Example Usage
Let's assume that we want to create a basic tank drive using 2 Talon SRX motor controllers on each side of the drive.  Usage would be as follows:
```java
// initialization method  
public void initDrive() throws MotorTypeMismatchException {  
    MotorController rightMaster = new TalonSRX967(0); // the constructor for all of the motor controller classes takes the id on the CAN bus
    MotorController rightSlave = new TalonSRX967(1);  // the constructor initializes the motor controller and sets it to be non-inverted by default.  
    MotorController leftMaster = new TalonSRX967(2);  // which can help avoid some annoying errors due to unintended inversions  
    MotorController leftSlave = new TalonSRX967(3);
    
    rightSlave.follow(rightMaster);
    leftSlave.follow(leftMaster);
}
```

```java
public void drive(double r, double l) {
    rightMaster.setPower(r);
    leftMaster.setPower(l);
}
```

Obviously, much more complicated drives can be made, but this serves as an example.  Now lets say that the hardware team has elected to swap the motors out for brushless motors.  All we have to change are 4 lines of code.
```java
// initialization method  
public void initDrive() throws MotorTypeMismatchException {  
    MotorController rightMaster = new SparkMaxBrushless967(0); // the constructor for all of the motor controller classes takes the id on the CAN bus
    MotorController rightSlave = new SparkMaxBrushless967(1);  // the constructor initializes the motor controller and sets it to be non-inverted by default.  
    MotorController leftMaster = new SparkMaxBrushless967(2);  // which can help avoid some annoying errors due to unintended inversions  
    MotorController leftSlave = new SparkMaxBrushless967(3);
    
    rightSlave.follow(rightMaster);
    leftSlave.follow(leftMaster);
}
```

As you can see from the example, it is very easy to implement drive code regardless of what kind of controllers you need to use for the application.  If the type of motor controller changes, one can simply change the initialization portion of the code, without needing to rewrite the drive logic itself.

You might have noticed that there is an exception that can be thrown in the above code.  This can be thrown by the `MotorController.follow()` method, if it is passed an incompatible motor controller.  For example, Talons can follow other Talons and Victors, but cannot follow SparkMAX controllers.  Following is a table of what can follow what:
### Talon SRX
#### Can Follow:
- Talon SRX
- Victor SPX

#### Cannot Follow:
- SparkMAX

### Victor SPX
#### Can Follow:
- Victor SPX
- Talon SRX

#### Cannot Follow:
- SparkMAX

### SparkMAX
#### Can Follow:
- SparkMAX

#### Cannot Follow:
- Talon SRX
- Victor SPX