Maps are the abstraction layer that we have in place for simulating hardware.

One of the issues that we've had with WPIlib over the years, is that there's no good way to mock up hardware during testing.
This is particularly important because there's a period of time when we're developing software, but the robot isn't assembled enough to do any testing.

The basic workflow looks like this:

- Inside a `maps.subsystem` package, create a `FooMap` class for each subsystem apart of `Foo`.
    - Some subsystems, particularly the drive related ones, have (or will have) maps built in to chopshoplib that can be extended or used as is.
- Have the `FooMap` contain functions to get all of the hardware that the subsystem needs.
    - Use chopshoplib wrapper classes when possible - `SmartMotorController` instead of `MotorController`, for instance.
    - If something is required that isn't supplied by the wrapper interface, pass it as a function reference.
- Create two constructors for `FooMap`.
    - The primary constructor should take each argument that gets supplied via the accessor functions.
    - The default constructor should initialize each argument with mock objects providing sane behavior.
- The `Foo` constructor takes the `FooMap` as an argument, and extracts the provided items.
    - `Foo` operates on the items from the map.
- Inside the `maps` package, create a `RobotMap` class.
    - This map is the top-level map for the entire robot.
    - It should contain functions for getting each subsystem map.
    - The top level map should return subsystem maps via default constructor.
- Inside the `maps` package, create a `HardwareRobotMap` class - replace with the name you want for the robot itself.
    - Inherit from `RobotMap`.
    - Override each function with maps for the hardware that is on that particular chassis.
    - Use the `@RobotMapFor` annotation on the class, providing the chassis' MAC address, accessible from the dashboard.
- Inside `Robot`, use a line similar to `private RobotMap map = getRobotMap(RobotMap.class, "frc.robot.maps", new RobotMap());`

This workflow is subject to change in the future.