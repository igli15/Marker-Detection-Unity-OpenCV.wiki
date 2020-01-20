### About:

"CalibrationData" is a scriptable objects which stores all the data gathered from [CalibrateCamera](CalibrateCamera) . Its data can saved/loaded from disc.

### Class Fields:

All the values that make up the camera matrix after calibration.

```c#
public double m00;
public double m01;
public double m02;
public double m10;
public double m11;
public double m12;
public double m20;
public double m21;
public double m22;
```
***

All the distortion coefficient values.

```c#
public double dis0;
public double dis1;
public double dis2;
public double dis3;
public double dis4;
```

***

The boolean will be false when the calibration process has never occurred before.
```c#
public bool hasCalibratedBefore = false;
```
***

The projection error received from [CalibrateCamera](CalibrateCamera).
```c#
public double projectionError = -1;
```
***

### Class Functions:

Registers the matrix and distortion data from the arrays.

```c#
public void RegisterMatrix(double[,] m);
public void RegisterDistortionCoefficients(double[] d);
```

***

Get the matrix and distortion data as arrays.

```c#
public double[,] GetCameraMatrix(ref double[,] m);
public double[,] GetCameraMatrix();
public double[] GetDistortionCoefficients(ref double[] d);
public double[] GetDistortionCoefficients();
```

***

Save and Load data from disc.

```c#
public void SaveData();
public void LoadData()
```