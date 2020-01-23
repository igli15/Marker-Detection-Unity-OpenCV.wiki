OpenCV Scene is an example scene which uses only OpenCV for detecting markers. For this scene manual calibration is required and if not provided then the marker detector will not work. To perform the camera calibration should check the [Calibration Scene Set up](Calibration-Scene-Set-up) . There is no camera controller currently for this marker detector either, that means you have to detect the markers every frame.

An introduction to marker detection with OpenCV can be found [here](https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html)

***

## The Scene

This is how the scene should look when you first open it.

The "Width" and "Height" input fields are to specify the web camera texture resolution. If it is not supported it will become the closest value to the supported resolution.

The "ToggleDebug" button toggles the mode of the marker detector. if turned on the markers outlines will be drawn on screen and the callback won't be thrown.

The white square image is where the web camera view will be rendered. It will automatically scale to fit the device's screen resolution.

<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/OpenCVScene.png">

***

## The Scene Graph

The important GameObjects in this scene graph are:
* "WebCamSetting" prefab which contains the input fields for the width and height and the "ToggleDebug" button.
* "OpenCvPrefab" Which contains all the objects needed to perform marker detection like the WebCamera and ARCamera. 

* "PlatformMarkers" are the marker behaviours that the detector is gonna look for.
* "GameObject" is the GameObject which is going to be placed on top of the marker when the marker is detected.

In the current scene "GameObject" is a plane and the Platform Markers are 4 marker behaviours which are positioned at each corner of the platform. 

<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/OpenCvSceneGraph.png" width="320" height="420">

***

## The OpenCV Marker Detector

These are the default OpenCVMarkerDetector values. If you want to know what each value does and how the MonoBehaviour works check out: [OpenCVMarkerDetector](OpenCVMarkerDetector) .

<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/OpenCvMarkerDetector.png" width="400" height="500">
