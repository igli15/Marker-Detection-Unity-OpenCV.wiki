### About:

"WebCameraSettings" is a ScriptableObject which contains the settings for the web camera used by open cv.

***

### Class Fields:

* "requestedWidth" is the width of the camera texture
* "requestedHeight"is the height of the camera texture
* "TextureFPS" is the refresh rate of the camera texture;
* "cameraIndex" is the index of the device's camera.

```c#
 public int requestedWidth = 1280;
 public int requestedHeight = 720;
 public int TextureFPS = 60;
 public int cameraIndex = 0;
```