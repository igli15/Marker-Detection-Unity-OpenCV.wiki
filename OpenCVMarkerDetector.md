### About:

OpenCVMarkerDetector is a subclass of AbstractMarkerDetector. The main difference between this and [ARFoundationMarkerDetector](ARFoundationMarkerDetector) is that there is no camera controller for this marker detector. Also the Web camera input is taken from Unity's [WebCamTexture](https://docs.unity3d.com/ScriptReference/WebCamTexture.html) and a custom class called [WebCamera](WebCamera).

Make sure to read the [AbstractMarkerDetector](AbstractMarkerDetector) to understand most of the functionality of this class.