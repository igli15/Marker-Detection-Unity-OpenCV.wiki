### About:

This is the base class for all Camera Trackers. Camera trackers is another way of displaying an object on top of a marker. CameraTracker will move the camera in front of the object instead of moving the object in front of the camera like [PlaceOnMarker](PlaceOnMarker) does.

### Class Fields:

A boolean flag that is true when the camera has to update its pose (position/rotation).
```c#
protected bool shouldReposition = false;
```

***

### Class Functions:

Virtual functions that are meant to be override. Check [ARCameraMarkerTracker](ARCameraMarkerTracker) as an example.
```c#
protected virtual void RepositionCamera();
protected virtual void ConcentrateOnTheClosestMarker(int[] markerIds);
```

***

Returns the marker's distance from the camera.

```c#
 protected float GetMarkerDistanceFromCamera(MarkerBehaviour m)
```

***

Subscribed to [AbstractMarkerDetector](AbstractMarkerDetector) OnMarkersDetected/OnMarkersLost events.

```c#
protected virtual void UpdateCameraPose(int[] ids);
protected virtual void StopUpdatingCameraPose(int[] ids);
```