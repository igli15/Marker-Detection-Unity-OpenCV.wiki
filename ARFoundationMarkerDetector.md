### About:

ARFoundationMarkerDetector is a subclass of AbstractMarkerDetector. The main difference between this and [OpenCVMarkerDetector](OpenCVMarkerDetector) is that the webcam input and camera controller are handled by AR-Foundation plugin, this class just listened to the events and uses the camera texture input for OpenCV marker detection.

Make sure to read the [AbstractMarkerDetector](AbstractMarkerDetector) to understand most of the functionality of this class.

***

### Class Fields:

[ARCameraManager](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.1/api/UnityEngine.XR.ARFoundation.ARCameraManager.html) is an AR-Foundation class. It provides the events such as  "OnCameraFrameReceived", which contain all the Camera data we need to process.

```c#
public ARCameraManager cameraManager;
```
***

The camera in the unity scene which represents the ARCamera.

```c#
public Camera arCamera;
```

***

* "maxPositionChangePerFrame" is the maximum position change (in Unity's units) the AR camera can do in one frame, if its more than that, the marker detection algorithm wont run.

* "maxRotationChangePerFrameDegrees" is the maximum rotation change the AR camera can do in one frame, if its more than that, the marker detection algorithm wont run.

```c#
public float maxPositionChangePerFrame = 0.5f;
public float maxRotationChangePerFrameDegrees = 1.5f;
```
***

The texture used to assign the raw pixel data we get from ARFoundation.
```c#
private Texture2D texture;
```
***

[XRCameraIntrinsics](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.1/api/UnityEngine.XR.ARFoundation.ARCameraManager.html?q=XRCameraI) is an AR-Foundation class which provides FOV and principal point values for the physical camera of the device.

This values are used to create the camera matrix used for algorithms so there is no need to do manual calibration anymore.

```c#
private XRCameraIntrinsics cameraIntrinsics;
```

***

[CalibrationData](CalibrationData) is a scriptable object which contains all the data needed for calibration. When the manual calibration process is finished the CalibrationData values are assigned and then it is saved locally to the device.

If the "UseCustomCalibration" boolean is set to true then the CalibrationData (manual calibration) will be used otherwise the AR-Foundation provided data will be used.

```c#
public bool UseCustomCalibration = false;
public CalibrationData calibrationData;
```
***

If "showOpenCvTexture" is set to true then the AR-Foundation web cam image will be streamed to the "openCvTexture". This is useful to see what data is streamed from the AR-Foundation Webcam to OpenCv algorithms.

```c#
public bool showOpenCvTexture = false;
public RawImage openCvTexture;
```

***

"PositionAndRotationTracker" is a MonoBehaviour which tracks the rotation and position change per frame. This component is attached to the AR camera in this case.

```c#
private PositionAndRotationTracker cameraPoseTracker;
```

***

### Class Functions:

The "OnCameraFrameReceived" is subscribed to ArCameraManager "frameReceived" event. 

Here is where we obtain an texture from ARFoundation and then pass it to the marker detection thread so that it can be processed and checked for markers.

```c#
unsafe void OnCameraFrameReceived(ARCameraFrameEventArgs eventArgs);
```