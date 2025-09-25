# StartPlatformBehave.cs

This script detects when the player leaves the starting platform and notifies the `TimerBehave` script.

## Public Variables

- `public TimerBehave tb`: A reference to the `TimerBehave` script.

## Methods

- `private void OnTriggerExit(Collider other)`: This method is called when a Collider exits the trigger. It checks if the exiting object has the "Player" tag and a `ControlUnit` component. If so, it calls the `leaveStartingPoint()` method on the `TimerBehave` script, which starts the timer.