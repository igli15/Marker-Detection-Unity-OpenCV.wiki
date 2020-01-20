"CalibrationScene" is an example scene which uses OpenCV for calibrating the camera. The camera calibration will can be saved/loaded on the disc. Camera Calibration for landscape is different than the one for portrait. If the calibration is done in landscape mode make sure to lock the application in landscape mode in the Unity's player settings and the same for portrait. 

To perform the calibration you must capture 5-30 frames of a checkerboard pattern. That means you must hold a checkerboard pattern in front of your camera and click the "RegisterCalibFrame" Button. Try to capture frames where the checkerboard pattern is in different orientation and it is held flat. 

Here is an image of the checkerboard pattern as an example:


<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/OpenCV/CalibbrationImages/chessboardpattern.jpg"  width="350" height="300">


You can read more about camera calibration with OpenCV [here.](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html)

***
 
## The Scene

* The red text on top left displays some debug data, like if the calibration has finished and what was the projection error after calibration.

* The "Width" and "Height" input fields are to specify the web camera texture resolution. If it is not supported it will become the closest value to the supported resolution.

* The white square image is where the web camera view will be rendered. It will automatically scale to fit the device's screen resolution.

* The bottom left input field is for the users to input the size in meters for the squares of the checkerboard pattern needed for the calibration.

* The 5 buttons control the [CalibrateCamera:](CalibrateCamera)
  1. The "RestartCalibration" button will reset the calibration.
  2. The 'RegisterCalibFrame" button will capture the current frame and try to find the checkerboard pattern and 
     store its data.
  3. The "Calibrate" button will start the calibration.
  4. The "FinishCalibration" button will load the scene with the specified index (calibration must be finished).
  5. The "SaveCalibration" button will save the calibration on disc.


<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/CalibrationScene.png">

***

## The Scene Graph

The important GameObjects in this scene graph are:
* "WebCamSetting" prefab which contains the input fields for the width and height and the "ToggleDebug" button.
* "Calibration" prefab Which contains all the objects needed to perform calibration of the WebCamera, like the [CalibrateCamera](CalibrateCamera) and all the buttons which control the calibration process. 


<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/CalibrationSceneGraph.png" width="320" height="380">

***

## Calibrate Camera Component

These are the default Camera Calibration values. If you want to know what each value does and how the MonoBehaviour check out: [CalibrateCamera.](CalibrateCamera)

<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/CalibrationComponents.png" width="400" height="500">
