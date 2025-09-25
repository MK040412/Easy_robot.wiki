# FinishPlatformBehave.cs

This script detects when the player enters the finish platform and notifies the `TimerBehave` script.

## Public Variables

- `public TimerBehave tb`: A reference to the `TimerBehave` script.

## Methods

- `private void OnTriggerEnter(Collider other)`: This method is called when a Collider enters the trigger. It checks if the entering object has the "Player" tag and a `ControlUnit` component. If so, it calls the `arriveFinishPoint()` method on the `TimerBehave` script, which stops the timer.