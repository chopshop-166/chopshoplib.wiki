Command Based Programming is derived from [WPIlib's Command Based Programming][], with some minor changes.

Within Chop Shop code, we try to create commands inline in the subsystems that require them.
If a command requires multiple subsystems, then it is created in `Robot`.

## Command Robot

`CommandRobot` is our wrapper around the `IterativeRobot` concept with the command scheduler built in.

It provides a handful of abstract functions for the purpose of organizing initialization commonly done in `robotInit`:

- `logBuildData` logs the git build information to help verify what build is running, and does not need to be overridden.
- `configureButtonBindings` is for mapping buttons and inputs to commands.
- `populateDashboard` is for putting things on the dashboard for driver information.
- `setDefaultCommands` is for assigning the default commands to each subsystem.

In addition, it uses a reflection-based API to look for any variables annotated with `@Autonomous`.
Any such variables are stored in a `SendableChooser` and sent to the dashboard, allowing the drivers to select an autonomous to use.
A variable marked as `@Autonomous(defaultAuto=true)` will be set as the default autonomous command.
Autonomous commands are cancelled when the teleoperated mode starts.
This behavior can be overridden by overriding the `getAutoCommand()` function.

Two functions, `resetSubsystems` and `safeStateSubsystems`, are used for resetting sensors and setting subsystems to their safe state.

## Smart Subsystem

In addition to the regular `SubsystemBase` operations, `SmartSubsystem` also adds a few more concepts:

- `Resettable` adds a `reset()` function to override, to reset sensors. It can be used as a command with `resetCmd()`.
- `HasSafeState` adds a `safeState()` function to override, to reset sensors. It can be used as a command with `safeStateCmd()`.
  It also provides a `stop()` function that creates a command that calls `safeState()`.
- `Commandable` adds wrappers for common command construction.

Normal subsystems should extend from `SmartSubsystemBase`, instead of WPIlib's `SubsystemBase`, to get these benefits.

There is a related class, `PresetSubsystem<E>`, which takes an enum of states, and ties it in to a PID subsystem with the Smart additions.

## Commandable

Helper functions exist in `Commandable` to wrap and create commands with names.
They are accessible from an instance of `CommandRobot`, or a `SmartSubsystem`.
If called from within a `SmartSubsystem` then it will automatically add that subsystem as a requirement of the command.

- `repeat` repeats a command multiple times
- `cmd` exposes a builder interface that allows the user to specify the functions they care about.
- `instant` creates an `InstantCommand` with the given name that calls the provided `Runnable` once.
- `running` creates a `RunCommand` with the given name that repeatedly calls the provided `Runnable`.
- `startEnd` creates a command that runs one thing when started, and another when it finishes.
    This is typically used with either a timeout or a `whileHeld` on a button that cancels the command when it's released.
- `waitUntil` creates a command that doesn't finish until the provided `BooleanSupplier` returns `true`.
- `initAndWait` calls an instant command and then waits until the provided `BooleanSupplier` returns `true`.
- `setter` calls the given function with the given value when its command is run.
- `runWhile` sets a motor controller to the given speed, and stops it when the command is interrupted/ends.
- `callAndWait` calls the provided function with the given value, and then waits until the provided `BooleanSupplier` returns `true`.
- `sequence` creates a command that calls several commands one after another.
  The difference between this one and the WPIlib one is that this one takes a mandatory name.
- `parallel` creates a command that calls several commands at the same time, and ends when they all end.
  The difference between this one and the WPIlib one is that this one takes a mandatory name.
- `race` creates a command that calls several commands. When the first one finishes it kills the others.
  The difference between this one and the WPIlib one is that this one takes a mandatory name.
- `deadline` creates a command that calls several commands. When a "limiter" command ends, it kills the others.
  The difference between this one and the WPIlib one is that this one takes a mandatory name.
- `conditional` runs one of two commands, depending on the `BooleanSupplier` value when executed.
- `unless` runs the provided command, unless the `BooleanSupplier` value is `false` when executed.
- `select` gets a command from a selection map (or function) and runs it when executed.

[WPIlib's Command Based Programming]: https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html