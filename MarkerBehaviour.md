### About:

"MarkerBehaviour" is a MonoBehaviour which contains all the functionality for a representation of a marker 
in Unity.
It also provides functionality to update the marker's pose (position/rotation/scale) from OpenCV coordinate system to Unity's coordinate system.

***

### Class Fields:

"MarkerPose" is a struct which contains position, rotation and scale values for a marker. Once OpenCv has detected a marker the marker pose will be update accordingly.

```c#
public struct MarkerPose
    {
        public Vector3 position;
        public Quaternion rotation;
        public Vector3 scale;
    }

private MarkerPose currentMarkerPose;

public MarkerPose GetCurrentPose()
    {
        return currentMarkerPose;
    }
```

***

"MarkerData" is a struct which contains corner and rejected image point arrays. [Point2f](https://docs.opencv.org/3.4/db/d4e/classcv_1_1Point__.html) is same as "Vector2" class but it's the one used by OpenCv. "corners" array will contain the 4 points detected from open cv which make up our marker. "rejectedImgPoints" array contains all the points OpenCv thought were part of the marker but it's algorithm decided they were not.
Can useful for debugging (NOTE: "rejectedImgPoints" is not used in this version).

```c#
public struct MarkerData
    {
        public Point2f[] corners;
        public Point2f[] rejectedImgPoints;
    }

private MarkerData currentMarkerData;
```
***

* "sizeInMeters" should be set to the real life size of the marker (in meters). This means the size of the actual marker image not the paper, starting from each black border.
* "markerId" should be set to the id which this marker behaviour will represent. That id will be registered and 
   when OpenCv will find a marker with that id it will update the data of this behaviour

```c#
[SerializeField] private float sizeInMeters = 1;
[SerializeField] private int markerId;
```

***

"OnMarkerDetected" and "OnMarkerLost" are unity events which are invoked when a marker is detected/lost.
These are the event which can be used to spawn/reposition a GameObject on the marker.

```c#
public UnityEvent OnMarkerDetected;
public UnityEvent OnMarkerLost;
```

***

"currentTransformationMatrix" is the matrix which transforms the markers space from OpenCv camera Space to Unity World space. The pose of the marker is created from this matrix.

```c#
private Matrix4x4 currentTransformationMatrix;

public Matrix4x4 GetMatrix()
   {
        return currentTransformationMatrix;
   }
```

***

### Class Functions:
The first version of CreateTransformationMatrix is the one where you pass the camera matrix "k" and distortion coefficients "d" received after doing manual camera calibration.
The second one [XRCameraIntrinsics](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.1/api/UnityEngine.XR.ARFoundation.ARCameraManager.html) is passed which is an AR-Foundation class and it contains all the calibration data needed without doing manual calibration.
"grayMat" is the grayed version of the captured image and if its passed in then [CornerSubPix](https://docs.opencv.org/2.4/modules/imgproc/doc/feature_detection.html?highlight=cornersubpix#cornersubpix) algorithm will be applied which refines the detected corners.

```c#
 private Matrix4x4 CreateTransformationMatrix(double[,] k, double[] d, Mat grayMat = null);
 private Matrix4x4 CreateTransformationMatrix(XRCameraIntrinsics cameraIntrinsics, Mat grayMat = null);
```
***

Updates Marker pose data by transforming the "transform matrix" received from open cv.
Additional rotation can be passed so that the whole world matrix is rotated accordingly, which is useful for AR-Foundation since there the camera view is on landscape mode and needs to be rotated properly.

```c#
private void UpdateMarkerPose(Matrix4x4 transformMatrix, Nullable<Vector3> additionalRotation = null);
```
***

Update Marker will create the transformation matrix and convert that to unity space. In the first version "corners" is the array received from open cv array of corners, k and d are manual calibration data and in the second version XRCameraIntrinsics from AR-Foundation are used instead.

```c#
public void UpdateMarker(Point2f[] corners, double[,] k, double[] d,Mat grayMat = null, Nullable<Vector3> additionalRotation = null);
public void UpdateMarker(Point2f[] corners,XRCameraIntrinsics cameraIntrinsics, Mat grayMat = null, Nullable<Vector3> additionalRotation = null);
```
***

* "SetMarkerIdAndSize" will set the id and meter size of the marker(in real life)
* "SetWorldSize" will just set the meter size of the marker in real life

```c#
public void SetMarkerIdAndSize(int id, float meters);   
public void SetWorldSize(float size);
```