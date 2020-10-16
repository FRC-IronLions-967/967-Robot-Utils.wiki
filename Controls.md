## Overview
As of this writing, there is only one class related to controllers in the utility library, under the package `frc.team967.controls`.  The class, `XBoxController`, emulates a standard Xbox 360 game controller by extending the `edu.wpi.first.wpilibj.Joystick` class.  In addition to the features the `Joystick` class normally provides, the `XBoxController` class maintains a `java.util.HashMap` of all buttons and POV buttons on the joystick, which are accessible by passing a string identifying the button instead of having to memorize button numbers.  IDs of the axes of the analog sticks and triggers are present as constants, and the values of these axes can also be accessed through the provided getter methods.

## Examples
Let's assume that we have a basic tank drive with two-speed gearboxes.  In order to provide easy control for drivers, the left and right analog sticks will control the left and right sides of the drive, the 'A' button will shift us into the higher gear, and the 'B' button will shift us into the lower gear.  This example will assume that you are familiar with basic command structure of FRC programs.  If you are not please refer to [this page](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html).  Our code will be as follows:
```java
// in your control file (usually just a class that groups all of the controllers used in one place)
public static XBoxController driver;

public Controls() {
    XBoxController driver = new XBoxController(0); // the constructor simply takes the id of the controller, 0 will usually display as player 1 on the Xbox controller itself

    driver.whenButtonPressed("A", new GearShiftHighCommand()); // these commands would be defined in a separate file
    driver.whenButtonPressed("B", new GearShiftLowCommand()); // again, see the WPI documentation for commands for more details
}

// in your drive subsystem
@Override
public void periodic() {
   // tankDrive(double lPower, double rPower)
   // see the Motor Controllers for a simple tank drive example, or check out the prewritten one
   tankDrive(Controls.driver.getLeftStickY(), Controls.driver.getRightStickY());
}
```

The use of `public static` variables is generally not considered a good practice, so a decent alternative is to package your controls into a singleton instance that maintains one instance of each controller.  This allows for universal access to the controllers, while regulating some of the issues with global variables.  For more info on the singleton design pattern, see [this](https://www.geeksforgeeks.org/singleton-class-java/).

```java
public class Controllers {
    private static Controllers instance;

    private XBoxController driverController;
    private XBoxController manipulatorController;

    private Controllers() {
        driverController = new XBoxController(0);
        manipulatorController = new XBoxController(1);
    }

    public static IO getInstance() {
        if(instance == null) instance = new IO();

        return instance;
    }

    // call this when teleop begins to ready all of your commands for the match
    // we've found it better to assign commands here to avoid resource conflicts with autonomous code
    public void telopInit() {
        // assign commands to buttons here
    }

    public XBoxController getDriverController() {
        return driverController;
    }

    public XBoxController getManipulatorController() {
        return manipulatorController;
    }
}
```

## Known Issues
As of this writing, the biggest known issue is that when a button without a command is pressed, the program will crash due to it trying to execute a null command.  Fixes are being looked at, but for now the best option is probably to just assign a command that does nothing and immediately returns to unused buttons.