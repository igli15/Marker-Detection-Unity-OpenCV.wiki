ARFoundation Scene is an example scene which uses ARFoundation and OpenCV for detecting markers. For this scene no manual calibration is required and if not provided the automatic calibration from ARFoundation will be used.

## The Scene 

This is how the scene should look when you first open it.

The "Option" box will be populated by ARFoundation and display the supported resolution for the device.

The "EnterText" input field is there for the user to put the size in meter of the markers.

![ARFoundationScene](https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/ARFoundationScene.png)

***

## The Scene Graph

The important GameObjects in this scene graph are:
* "ARFoundationDebugCanvas" which contains the input field, the resolution dropdown and optionally the rendered open cv texture. 
* "ARFoundationPrefab" Which contains all the objects needed to perform marker detection.
* Platform Markers are the marker behaviours that the detector is gonna look for.
* TestMarkerObject is the GameObject which is going to be placed on top of the marker when the marker is detected.

In the current scene TestMarkerObject is a plane and the Platform Markers are 4 marker behaviours which are positioned at each corner of the platform. 

<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/ARFoundationSceneGraph.png" width="200" height="400">

***

## ARFoundation Marker Detector Component

These are the default ARFoundationMarkerDetector values. If you want to know what each value does and how the MonoBehaviour check out: [ARFoundationMarkerDetector](ARFoundationMarkerDetector).

<img src="https://github.com/igli15/Marker-Detection-Unity-OpenCV/blob/master/New%20Unity%20Project/Assets/DocumentationScreenshots/ARFoundationMarkerDetector.png" width="300" height="400">