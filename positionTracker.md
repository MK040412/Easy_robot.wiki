# PositionTracker.cs

This script records the robot's position at regular intervals during gameplay and calculates the total distance traveled using various interpolation methods. It automatically saves the data to a CSV file when the game finishes normally.

---

## Public Variables

### Recording Settings

- **`public string experiment`**: The name of the experiment/test run. This will be recorded in the CSV file. Default: `"ours"`.
- **`public string interpolation`**: The interpolation method used to calculate distance. Options: `"linear"`, `"b-spline"`, `"nurbs"`. Default: `"b-spline"`.
- **`public float recordSec`**: The time interval (in seconds) between position recordings. Range: 0.005 to 10.0 seconds. Default: `0.1`.
- **`public string csvFilePath`**: The file path where position data will be saved. Default: `"position_data.csv"`.
- **`public int maxRecordedPositions`**: Maximum number of positions to record (memory safety limit). Default: `200000`.

### References

- **`public Rigidbody rb`**: Reference to the spacecraft's Rigidbody component for position tracking.
- **`public TimerBehave timerBehave`**: Reference to the TimerBehave component to detect game start/end and retrieve completion time.

---

## Private Variables

- **`private List<Vector2> recordedPositions`**: Stores all recorded 2D positions (x, y coordinates).
- **`private float recordTimer`**: Internal timer for tracking when to record the next position.
- **`private bool isTracking`**: Flag indicating whether position recording is currently active.

---

## Methods

### Public Methods

- **`public void StartTracking()`**: Starts position recording. Called automatically when the robot leaves the starting platform.
- **`public void OnGameFinished()`**: Stops recording, calculates distance using the selected interpolation method, and saves data to CSV. Called automatically when the robot reaches the finish platform.

### Private Methods

#### Recording

- **`private void RecordPosition()`**: Records the current position (x, y) of the robot. Stops recording if `maxRecordedPositions` is reached.

#### Distance Calculation

- **`private float CalculateDistance()`**: Calculates total distance based on the selected interpolation method.
- **`private float CalculateLinearDistance()`**: Calculates distance by summing straight-line distances between consecutive recorded positions.
- **`private float CalculateBSplineDistance()`**: Calculates distance using cubic B-spline interpolation with 10 segments between each set of 4 control points.
- **`private float CalculateNURBSDistance()`**: Calculates distance using NURBS (Non-Uniform Rational B-Splines) interpolation with uniform weights.

#### Interpolation Helpers

- **`private Vector2 CalculateCubicBSplinePoint(Vector2 p0, Vector2 p1, Vector2 p2, Vector2 p3, float t)`**: Computes a point on a cubic B-spline curve given 4 control points and parameter t.
- **`private List<float> GenerateKnotVector(int numControlPoints, int degree)`**: Generates a uniform knot vector for NURBS calculation.
- **`private Vector2 CalculateNURBSPoint(float t, int degree, List<float> knots, List<float> weights)`**: Computes a point on a NURBS curve.
- **`private float CalculateBasisFunction(int i, int degree, float t, List<float> knots)`**: Recursively calculates the B-spline basis function (Cox-de Boor formula).

#### Data Saving

- **`private void SaveToCSV(float distance, float completionTime)`**: Saves experiment data to CSV file in append mode. Creates file with headers if it doesn't exist.

---

## CSV Output Format

The script saves data in the following format:
```csv 
test,time,distance,x1,y1,x2,y2,...
ours,45.23,150.5,0,0,1.2,0.5,2.4,1.0,3.5,1.5,...
ours,43.87,148.3,0,0,1.1,0.6,2.3,1.1,3.4,1.4,...
```