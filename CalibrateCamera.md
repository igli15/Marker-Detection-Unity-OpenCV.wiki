### About

"CalibrateCamera" is a MonoBehaviour which does the calibration of the physical web camera and populates the data of [CalibrationData](CalibrationData) scriptable object.

You can read about OpenCV camera calibration [here](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html#camera-calibration-with-opencv) .

***

### Class Fields:

The [WebCamera](WebCamera) which the rendered camera view will be taken from.

```c#
public WebCamera webCamera;
```

***

The amount of inner squares that make up the checkerboard pattern. Inner means if the board is NxN size then the inner board size is (N-1)x(N-1).

```c#
public int boardWidth;
public int boardHeight;
```
***

The size in meters of one square of the checkerboard pattern.
```c#
public float squareSizeMeters;
```

***

The calibration flags that will be passed to open cv algorithms. The defaults ones are tested and work on MAC and IOS devices. For Android and Windows different calibration flags might be required. You can read more about the calibration flags [here](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#calibratecamera)

```c#
public OpenCvSharp.CalibrationFlags calibrationFlags;
```

***

A reference to the [CalibrationData](CalibrationData) ScriptableObject that will be populated.

```c#
public CalibrationData calibrationData;
```

***

The image matrix and the grayed image matrix which contain the raw pixel data of the rendered camera texture.

```c#
private Mat mat;
private Mat grayMat = new Mat();
```
***

* "corners" is a list of all corners found by [Cv2.FindChessboardCorners](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#findchessboardcorners) function.

* "obj" are the world space position of each square. Z should always be 0.

```c#
private List<Point2f> corners = new List<Point2f>();
private List<Point3f> obj = new List<Point3f>();
```

***

A list of list of all obj corner points found per square of the checkerboard. This lists will be passed to the [CalibrateCamera](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#calibratecamera) OpenCv function.

```c#
private List<List<Point2f>> cornerPoints = new List<List<Point2f>>();
private List<List<Point3f>> objPoints = new List<List<Point3f>>();
```
***

The thread on which the calibration will run on.

```c#
private Thread calibrationThread = null;
```
***

Booleans that keep track of which stage the calibration process is on.
```c#
private bool reset = false;
private bool captureFrame = false;
private bool calibrate = false;
```
***

Events That are thrown for each stage of the calibration.

```c#
public static Action<CalibrationData> OnCalibrationFinished;
public static Action OnCalibrationStarted;
public static Action OnCalibrationReset;
```
***

### Class Functions:

Starts the calibration thread.

```c#
public void StartCalibrateAsync();
```

***

Will calibrate the physical camera and populate all the data of [CalibrationData](CalibrationData) class.

```c#
 private void Calibrate()
```

***

Will capture the current rendered frame of the web cam texture and collect all the checkerboard pattern data needed and store them. The calibration process needs at least 5 images and for a really good calibration 20-30 images.

```c#
public void RegisterCurrentCalib();
```
***

Functions which change the state of the calibration process.

```c#
public void CaptureFrame();
public void StartCalibration();
public void Reset();
```

***

Stops the calibration process and cleans the collected data.

```c#
public void ResetCalibrationImmediate();
```

