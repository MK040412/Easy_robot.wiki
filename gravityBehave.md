# gravityBehave.cs

This script simulates a gravitational force on any Rigidbody that enters its trigger zone.

## Public Variables

- `public float starMass`: The mass of the object exerting the gravitational force. This is used to calculate the strength of the gravitational pull.

## Methods

- `public void OnTriggerStay(Collider other)`: This method is called almost every frame for every Collider `other` that is touching the trigger.
  - It checks if the `other` Collider has the "Player" tag.
  - If the condition is met, it gets the `Rigidbody` component of the `other` object and applies a gravitational force to it.
  - The force is calculated using the formula: `F = G * (m1 * m2) / r^2`, where `G` is the gravitational constant (represented by `starMass` in this script), `m1` is the mass of the star, `m2` is the mass of the other object, and `r` is the distance between them.