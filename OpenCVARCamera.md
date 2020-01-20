### About:

This MonoBehaviour will calibrate the scene's camera based on the physical camera calibration data.

### Class Fields:

The scene camera that will be calibrated.

```c#
public Camera arCam;
```
***

The UI GameObject which the camera view is rendered to.

```c#
public GameObject outputImage;
```

***

The saved [CalibrationData](CalibrationData) from the physical camera calibration.
```c#
public CalibrationData calibrationData;
```

***

Cached values needed to check if the rendered camera texture size changed.
```c#
private Vector2 currentScreenSize = Vector2.zero;
private Vector2 currentRectSize = Vector2.zero;
private Vector2 oldRectSize = Vector2.zero;
```
***

### Class Functions:

This is the Function which Calibrated the scene camera. The FOV of the camera will change based on the physical calibration data. This function will be called only if the texture resolution changed.

```c#
private void Calibrate();
```

