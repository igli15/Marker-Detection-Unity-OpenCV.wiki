### About:

ARFoundationMarkerDetector is a subclass of AbstractMarkerDetector. The main difference between this and [OpenCVMarkerDetector](OpenCVMarkerDetector) is that the webcam input and camera controller are handled by AR-Foundation plugin, this class just listened to the events and uses the camera texture input for OpenCV marker detection.

Make sure to read the [AbstractMarkerDetector](AbstractMarkerDetector) to understand most of the functionality of this class.