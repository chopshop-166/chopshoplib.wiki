The Digital package provides wrappers for digital input and output.

- `DigitalInputSource` converts a lambda to an object that can be sent to the dashboard.
- `DigitalOutputDutyCycle` is a `DigitalOutput` that stores the PWM rate when `enablePWM` is called.
  Since it provides only extended functionality, this should always be used over `DigitalOutput`.
- `IDigitalOutput` is an interface that provides the same functions as WPIlib's `DigitalOutput`.
  This is used for the maps as the return value.
- `MockDigitalInput` and `MockDigitalOutput` are mocks that can be used in a map if the real hardware doesn't exist.
- `WDigitalInput` combines WPIlib's `DigitalInput` and our `DigitalInputSource`, providing "invert" functionality.