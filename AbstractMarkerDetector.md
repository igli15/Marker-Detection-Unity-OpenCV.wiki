### About:

"AbstractMarkerDetector" is a MonoBehaviour abstract class which provides common functionality and fields for all types of marker detectors.
This class will do the marker detection in a separate thread.

That thread will wait until the "thread counter" is incremented which is incremented only when an image is passed from the web camera. If you are using AR-Foundation the webcamera view is given as a callback while if you are using OpenCV only then the webcamera view is given from [WebCamera](WebCamera) class.

This class will also call the "UpdatePose" function of [MarkerBehaviour](MarkerBehaviour) class, as well as invoke their found/loss events.

In the project there are 2 types of MarkerDetectors:

1. [ARFoundationMarkerDetector](ARFoundationMarkerDetector)

2. [OpenCVMarkerDetector](OpenCVMarkerDetector)                                       

***

### Class Fields:

"DetectionParameters" struct is a struct which contains all open cv detection parameter values.

The comments are the default value of the parameter.

You can read about what each parameter does [here](https://docs.opencv.org/3.4/d1/dcd/structcv_1_1aruco_1_1DetectorParameters.html).

```c#
[Serializable]
    public struct DetectionParameters
    {
        public int adaptiveThreshWinSizeMin; //3
        public int adaptiveThreshWinSizeMax; //23
        public int adaptiveThreshWinSizeStep; //10
        public double adaptiveThreshConstant; //7
        public double minMarkerPerimeterRate; //0.03
        public double maxMarkerPerimeterRate; //4.0
        public double polygonalApproxAccuracyRate; //0.03
        public double minCornerDistanceRate; //0.05
        public int minDistanceToBorder; //3
        public double minMarkerDistanceRate; //0.05
        public int cornerRefinementWinSize; //5
        public int cornerRefinementMaxIterations; //30
        public double cornerRefinementMinAccuracy; //0.1
        public int markerBorderBits; //1
        public int perspectiveRemovePixelPerCell; //8
        public double perspectiveRemoveIgnoredMarginPerCell; //0.13
        public double maxErroneousBitsInBorderRate; //0.35
        public double minOtsuStdDev; //5.0
        public double errorCorrectionRate; //0.6
        
    }

public DetectionParameters detectionParamsStruct;
```

***

These static events are thrown every time open cv detects a set of markers on the image. The array of the ids of the detected markers is passed too.

```c#
public static event Action<int[]> OnMarkersDetected;
public static event Action<int[]> OnMarkersLost;
```
***

"markerDictionaryType" is the type of marker dictionary you choose for OpenCV to detect. There are multiple types for example 4x4,5x5,6x6. You can read more about marker dictionaries [here](https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html).

```c#
public PredefinedDictionaryName markerDictionaryType;
```
***

This boolean flag will determine if openCV will apply corner refinement algorithm when detecting markers.
When it is set to true the marker detection quality will increase however complexity of the algorithm will increase too.

```c#
[SerializeField] private bool doCornerRefinement = true;
```
***

Flag that determines if marker's OnFound/OnLost callbacks should be thrown.
```c#
public bool throwMarkerCallbacks = true;
```

***

Time in second the marker thread will wait till it processes a new web camera image. If it set to 0 then the marker detector will try to detect markers as fast as it can. (heavy for performance)

```c#
public float markerDetectorPauseTime = 0;
```
***

The [Mat](https://docs.opencv.org/3.4/d3/d63/classcv_1_1Mat.html) an OpenCV n-dimensional array class. In this case they are used to hold the raw pixel data for our web cam image. The "grayedImg" will hold the pixel data for the grayed version of the original img. "img" is the main image taken from the web cam texture and the "imgBuffer" is a buffer that is filled to let the marker detection know that there is a new image to process and work on that one until it's finished.
An important thing to keep in mind about "Mat" class is that if its data is changed the Mat must be disposed first otherwise the data are not cleared natively and it will result in memory leaks. The image is grayed for both ARFoundation and OpenCv marker detectors.

```c#
protected Mat grayedImg = new Mat();
protected Mat img = new Mat();
protected Mat imgBuffer;
```

***

* "allDetectedMarkers" is a c# dictionary which will hold a reference to all detected markers based on their id, this is useful for OnMarkerFound marker callback.
* "lostIds" is a c# list which contains all the lost marker ids for this frame. This is used to throw OnMarkerLost callbacks.

```c#
protected Dictionary<int, MarkerBehaviour> allDetectedMarkers = new Dictionary<int, MarkerBehaviour>();
protected List<int> lostIds = new List<int>();
```
***

* "corners" is a 2D array which hold all the marker corners for all the markers detected this frame. For example corners[0][1] will hold the second corner point for the first marker and so on. The orientation of the corner points is clockwise

* "ids" will hold all the ids of the markers found.

Both of the arrays will be filled by openCV when calling [CvAruco.DetectMarkers](https://docs.opencv.org/master/d9/d6a/group__aruco.html#gab9159aa69250d8d3642593e508cb6baa) function.

```c#
protected Point2f[][] corners;
protected int[] ids;
```
***

These are all the thread related properties.

* "detectMarkersThread" is a c# Thread which is started on Init and keeps waiting for a new image to process.
* "updateThread" is a flag which pauses/continues the update of the thread.
* "threadCounter" is incremented when an image is provided by the main thread and changed back when the image processing by the thread is done. The int is changed by using the [Interlocked](https://docs.microsoft.com/en-us/dotnet/api/system.threading.interlocked?view=netframework-4.8) c# class. This is not the number of threads. It is a counter which maintains what state the marker detection process is on.

```c#
private Thread detectMarkersThread;
protected bool updateThread = false;
protected int threadCounter = 0;
```
***

### Class Functions:

"Init" will create all the needed data to start detecting markers like setting up detection parameters and getting the dictionaries. It also will start the marker detection thread.

```c#
protected virtual void Init();
```

***

Starts the "detectMarkersThread" marker thread. It is called by "Init" function.

```c#
private void DetectMarkerAsync();
```
***

This is the method called by the other thread. It contains the marker detection loops and also calls the open cv detect marker native functions when a new image is passed from the main thread. All the callback will be called if the flag is set true.
```c#
private void DetectMarkers();
```
***

This 2 function will handle the calling of markers callbacks. They are overwritten by the subclasses because of the differences between OpenCV and AR-Foundation implementation.

```c#
protected virtual void CheckIfLostMarkers();
protected virtual void CheckIfDetectedMarkers();
```

***

Assigns the "detectionParamsStruct" struct values to the open cv detection parameter class. Called by "Init" function.

```c#
private void AssignDetectorParameterStructValues()
```