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

