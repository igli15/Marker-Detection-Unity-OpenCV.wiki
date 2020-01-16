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