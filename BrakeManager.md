# BrakeManager.cs

This script manages all `BrakeBehave` components associated with a rocket, applying a collective braking force to its `Rigidbody`.

## Public Variables

- `public ControlUnit cu`: A reference to the `ControlUnit` script, which provides the list of `BrakeBehave` components.
- `public Rigidbody rb`: The `Rigidbody` of the rocket to which the braking forces will be applied.
- `public float brakeConstant`: A global constant for the braking torque. This value can be overridden in individual `BrakeBehave` components.

## Private Variables

- `private float stopSpeed`: The speed threshold below which the rocket is considered to be stopped. This helps prevent physics jitter when the rocket is nearly stationary.
- `private float safetyFactor`: A factor used to prevent the braking impulse from exceeding a certain percentage of the rocket's momentum, which prevents the rocket from stopping too abruptly or reversing.

## Methods

- `void Reset()`: This method is called when the script is first added to a GameObject or when the `Reset` command is used in the Inspector. It attempts to automatically find the rocket's `Rigidbody` by searching for a GameObject with the "Player" tag and a `ControlUnit` component.

- `void FixedUpdate()`: This method is called at a fixed time interval and is used for physics calculations.
  - It first checks if the `rb`, `cu`, and `cu.brake` list are all valid and not empty.
  - It then iterates through all the `BrakeBehave` components in the `cu.brake` list, computing the force and position for each brake.
  - The total force is calculated, and a scaling factor `k` is determined to prevent over-braking. If the rocket's speed is above `stopSpeed`, `k` is calculated to ensure the braking impulse doesn't exceed the rocket's momentum (multiplied by the `safetyFactor`). If the speed is below `stopSpeed`, `k` is reduced to lessen the braking force.
  - Finally, the scaled braking forces are applied to the rocket's `Rigidbody` at their respective positions as impulses.