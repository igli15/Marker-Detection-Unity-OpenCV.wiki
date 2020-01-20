### About:

"MarkerManager" is a static class which contains a reference to all MarkerBehaviours in the scene. 

### Class Fields:

All the registered markers will be stored in "allMarkersDictionary".

```c#
private static Dictionary<int, MarkerBehaviour> allMakers = new Dictionary<int, MarkerBehaviour>();
```

***

### Class Functions:

Registers a marker to the dictionary.

```c#
public static void RegisterMarker(MarkerBehaviour m);
```

***

Tries to get a marker from dictionary and returns it. Will return null if the marker is not in the dictionary.

```c#
public static MarkerBehaviour GetMarker(int markerId);
```

***

Will return true if the dictionary contains the marker.

```c#
public static bool IsMarkerRegistered(int markerId);
```
