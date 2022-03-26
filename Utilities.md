There are several utilities provided that don't fit into any other category.

## Box

`Box` is a box.
Lambdas require final references to the variables that they use.
For class variables, this is fine because `this` is used as the final reference.
But if an inline command needs state, it's not always logical to make the state a class variable.
For that reason, `Box` exists.
You can make a `final Box<T>` that stores the actual data inside it.
The box acts as a final object, with mutable contents.

## Interfaces

`HasSafeState` and `Resettable` are interfaces that can be used to add logic to subsystems.

`HasSafeState` marks a subsystem as something that has a known "safe" state.
Normally this entails stopping all motors and disabling all pneumatics.

`Resettable` marks a subsystem as something that has internal state that might need to be reset.
This might be encoder or gyro values, or other measurements that might not be known on startup.

## Persistence Check

`PersistenceCheck` is a `BooleanSupplier` that wraps around another.
This is used to make sure that a given measurement is true for a certain amount of time.

When it is checked, it will check the provided supplier.
If it's `true`, it increments an internal count.
If it's `false`, it resets the internal count to 0.
Finally, it returns whether the internal count is greater than the persistence check's threshold.

## Sample Buffer

`SampleBuffer` provides a circular buffer of measurements.
When the maximum measurement count is reached, it starts removing the oldest measurements from the internal list.