SimulationFramework's input API is designed to be simple and usable, following a simplistic and consistent paradigm.

## Up/Down/Pressed/Released Pattern
Generally, when an input device has a button, the state of that button can be queried in four ways:
- `IsButtonDown` - True if the button is pressed this frame, false if it is not.
- `IsButtonUp` - The opposite of `IsButtonDown`.
- `IsButtonPressed` - True only on the first frame the button is down. For each press of the button, this is only true for one frame.
- `IsButtonReleased` - Similar to `IsButtonPressed`, but instead is true only on the first frame which the button is up.


## Mouse
The `Mouse` class provides access to mouse input, such as buttons, the scroll wheel, and its position.

## Keyboard
The `Keyboard` class provides access to key events and char events.

