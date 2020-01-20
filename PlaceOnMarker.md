### About:

"PlaceOnMarker" is a MonoBehaviour which will translate/rotate/scale an specified GameObject based on top of a specified [MarkerBehaviour](MarkerBehaviour).

### Class Fields:

The "marker" which the "obj" will be placed on top of.

```c#
public MarkerBehaviour marker;
public GameObject obj;
```

***

### Class Functions:

Updates the position/rotation/scale of the GameObject based on [MarkerBehaviour](MarkerBehaviour) pose.
```c#
UpdatePose();
```