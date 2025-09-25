# AccelBehave.cs

This script applies a constant acceleration to a Rigidbody within a trigger zone.

## Public Variables

- `public Vector3 accel`: The acceleration vector to be applied to the Rigidbody. This can be set in the Inspector.

## Methods

- `void OnTriggerStay(Collider other)`: This method is called almost every frame for every Collider `other` that is touching the trigger.
  - It checks if the `other` Collider has the "Player" tag and a `ControlUnit` component.
  - If both conditions are met, it gets the `Rigidbody` component of the `other` object and applies a force equal to `rb.mass * accel`. This results in a constant acceleration defined by the `accel` vector, regardless of the object's mass.