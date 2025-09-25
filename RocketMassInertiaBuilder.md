# RocketMassInertiaBuilder.cs

This script calculates the total mass, center of mass (CoM), and moment of inertia of the rocket and applies them to the `Rigidbody` component. The calculations are based on the properties of the rocket's body, thrusters, and brakes.

## Public Variables

- `public Rigidbody rb`: A reference to the rocket's `Rigidbody` component.
- `public float bodyMass`: The mass of the rocket's body in kilograms.
- `public float bodyLength`: The length of the rocket's body in meters, used for inertia calculations.
- `public float brakeMass`: The mass of a single airbrake in kilograms.
- `public float brakeLength`: The length of a single airbrake in meters, used for inertia calculations.
- `public float thrustMassDivisor`: A divisor used to calculate the mass of a thruster from its maximum thrust (`mass = maxThrust / thrustMassDivisor`).
- `public bool exaggerateIxIz`: If true, the moments of inertia around the X and Z axes are multiplied by `lockMultiplier` to stabilize the rocket's yaw.
- `public float lockMultiplier`: The multiplier used to exaggerate the IX and IZ moments of inertia.

## Methods

- `void Reset()`: This method is called when the script is first added to a GameObject or when the `Reset` command is used in the Inspector. It attempts to automatically get the `Rigidbody` component.

- `void Start()`: This method is called when the script is first initialized. It calls the `Rebuild()` method to perform the initial mass, CoM, and inertia calculations.

- `[ContextMenu("Rebuild Mass/CoM/Iy")] public void Rebuild()`: This method can be manually triggered from the component's context menu in the Inspector. It performs the following steps:
  1.  It gathers all `ThrusterBehave` and `BrakeBehave` components that are children of the rocket.
  2.  It calculates the mass of the rocket body, each thruster, and each brake.
  3.  It calculates the total mass of the rocket.
  4.  It calculates the center of mass (CoM) of the rocket in local space.
  5.  It calculates the moment of inertia around the Y-axis (yaw).
  6.  It sets the `mass`, `centerOfMass`, and `inertiaTensor` of the `Rigidbody` component.