### About:

"ARCameraMarkerTracker" is a subclass of [AbstractARCameraTracker](AbstractARCameraTracker). It will move the reposition the camera at right position so it appears to look at the marker object. It will also focus on the closest marker and optionally check the direction marker is facing compared to the camera.

***

### Class Fields:

The [MarkerBehaviour](MarkerBehaviour) and its Transform that is currently being tracked.

```c#
private MarkerBehaviour trackingTarget;
public Transform currentTrackedMarkerTransform;
```
***

The camera in the scene which represents the ArCamera.

```c#
public Camera arCamera;
```
***

These are the angles which are used to check if the marker object flipped upside down if there was a bad pose estimation. If it would be flipped then we wont track the marker.

```c#
public float maxAngle = 100;
public float minAngle = 75;
```

***

This is the dot product value of the ARCamera's forward direction and the marker's forward direction. You can use this to do direction filters. If its -1 nothing will happen.

```c#
 [Range(-1,1)]
 public float minDirectionDotProductValue = -1;
```
***

A list of markers which is populated and cleaned every frame.
```c#
private List<MarkerBehaviour> markersCache = new List<MarkerBehaviour>();
```
