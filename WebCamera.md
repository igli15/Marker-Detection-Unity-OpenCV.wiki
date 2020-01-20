### About:

The WebCamera class is responsible for rendering the [WebCamTexture](https://docs.unity3d.com/ScriptReference/WebCamTexture.html) view. It will take care of setting up physical cameras and their properties and it provides the "OnProcessTexture" which is the event used for marker detection.
It also has the functionality to change the camera view resolution at runtime.

***

### Class Fields:

The GameObject which the camera view will be rendered too. It must have a "RawImage" Component attached to it.

```c#
public GameObject imageGameObject;
```

***

[WebCameraSettings](WebCameraSettings) is a ScriptableObject which contains the initial settings of the web camera.

```c#
public WebCameraSettings webCamSettings;
```

***

All the data needed to take the web cam info and render in into the "renderedTexture".

```c#
private WebCamDevice? webCamDevice;
private WebCamTexture webCamTexture;
private Texture2D renderedTexture;
```

***

The components need from "imageGameObject" GameObject.

```c#
private RawImage rawImage;
private RectTransform imgRectTransform;
```

***

"OnProcessTexture" event and delegate. This the event the [OpenCVMarkerDetector](OpenCVMarkerDetector) will subscribe to do the marker detection. It  passes in the input texture and then the outputs will be changed by the marker detector itself.

```c#
 public delegate bool OnProcessTextureDelegate(WebCamTexture input, ref Texture2D output,
        ARucoUnityHelper.TextureConversionParams textureConversionParams);

 public event OnProcessTextureDelegate OnProcessTexture;
```

***

"OnTextureResolutionChanged" event will be called every time the resolution of the camera texture is changed.
```c#
public delegate void OnTextureResolutionChangedDelegate(int newWidth, int newHeight);
public event OnTextureResolutionChangedDelegate OnTextureResolutionChanged;
```
***

### Class Functions:

"SetUpPhysicalCamera" will check for physical cameras and create the WebCamTexture with the provided settings.
"deviceIndex" is the index of the web camera.

```c#
public void SetUpPhysicalCamera(int deviceIndex);
```
***

Assigns a new resolution to the camera texture.
```c#
public void AssignNewCameraTextureResolution(int requestedWidth, int requestedHeight, bool play = true);
```
***

This function will the apply the WebCamTexture data to the raw image and adjust its size.
```c#
 private void RenderFrame();
```
***

This will apply the OpenCV TextureConversionParameters parameters.

```c#
private void ReadTextureConversionParameters();
```

