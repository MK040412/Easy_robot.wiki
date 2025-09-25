# CameraBehave.cs

This script controls the camera's position and rotation to follow a target GameObject, typically the player's plane.

## Public Variables

- `public GameObject plane`: The target GameObject for the camera to follow.
- `public bool followAngle`: If true, the camera will also follow the yaw (Y-axis rotation) of the target.

## Private Variables

- `private Vector3 displacement`: The initial position offset between the camera and the target.
- `private Quaternion angleDisplacement`: The initial rotation offset between the camera and the target.

## Methods

- `void Start()`: This method is called when the script is first initialized. It calculates and stores the initial position and rotation offsets between the camera and the target.

- `void LateUpdate()`: This method is called once per frame, after all `Update` functions have been called. This is the best place to put camera control code, as it ensures the target has moved before the camera updates its position.
  - If `followAngle` is true, the camera will match the target's yaw rotation while maintaining its relative position and rotation offsets.
  - If `followAngle` is false, the camera will only maintain its position offset from the target, without rotating.