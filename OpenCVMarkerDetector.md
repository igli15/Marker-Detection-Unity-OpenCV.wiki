### About:

OpenCVMarkerDetector is a subclass of AbstractMarkerDetector. The main difference between this and [ARFoundationMarkerDetector](ARFoundationMarkerDetector) is that there is no camera controller for this marker detector. Also the Web camera input is taken from Unity's [WebCamTexture](https://docs.unity3d.com/ScriptReference/WebCamTexture.html) and a custom class called [WebCamera](WebCamera).

Make sure to read the [AbstractMarkerDetector](AbstractMarkerDetector) to understand most of the functionality of this class.

***

### Class Fields:

[WebCamera](WebCamera) is a class which wraps all the functionality needed to maintain Unity's "WebCamTexture".
It provides "OnProcessTexture" event which this class subscribes too in order to process the newest WebCamTexture.

```c#
public WebCamera webCamera;
```

***

if set to true then the marker's outline will be drawn into the output texture so it can bee seen by the user.

```c#
public bool drawMarkerOutlines = false;
```

***

[CalibrationData](CalibrationData) is a scriptable object which contains all the data needed for calibration. When the manual calibration process is finished the CalibrationData values are assigned and then it is saved locally to the device.

For this marker detector this has to be assigned in order for the marker detection to work.

```c#
public CalibrationData calibrationData;
```

***

### Class Functions:

"ProcessTexture" is where the texture is converted to Mat and then passed to OpenCV to be processed. 

* input is the WebCameraTexture we get from unity.
* output will be a Texture2D which is applied to a raw image and displayed to the user's screen. Check [WebCamera](WebCamera) class
* TextureConversionParams is an OpenCv class which takes care for the modification of the texture like mirroring it in an axis.

```c#
private bool ProcessTexture(WebCamTexture input, ref Texture2D output,ARucoUnityHelper.TextureConversionParams textureParameters);
```

***

Toggles Debug mode for this marker detector. If toggled on then the marker callback wont be thrown and the marker's borders will be drawn in the output texture.

```c#
public void ToggleDebugMode();
```