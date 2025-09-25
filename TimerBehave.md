# TimerBehave.cs

This script implements a timer that starts when the player leaves a starting area and stops when the player reaches a finish area. It also calculates a total score based on the time and the number of collisions.

## Public Variables

- `public float panaltyForCollision`: The penalty time in seconds that is added to the timer for each collision.
- `public float timer`: The current time in seconds.
- `public bool inControl`: A boolean that indicates whether the timer is currently running.
- `public TMP_Text timer_text`: A reference to the TextMeshPro text element that displays the current time.
- `public TMP_Text total_text`: A reference to the TextMeshPro text element that displays the total score.
- `public CollisionDetector cd`: A reference to the `CollisionDetector` script, which provides the number of collisions.

## Methods

- `public void leaveStartingPoint()`: This method is called by the `StartPlatformBehave` script when the player leaves the starting area. It sets `inControl` to true, which starts the timer.

- `public void arriveFinishPoint()`: This method is called by the `FinishPlatformBehave` script when the player reaches the finish area. It sets `inControl` to false, which stops the timer, and calculates the total score by adding the collision penalty to the final time. It also disables the `CollisionDetector`.

- `void Update()`: This method is called once per frame. If `inControl` is true, it increments the `timer` and updates the `timer_text`.