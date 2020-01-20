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

[WebCameraSettings] is a ScriptableObject which contains the initial settings of the web camera.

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
