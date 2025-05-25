## Sensor Fusion – Kalman Filter

A Kalman Filter is used to fuse data from three sources: the Thingy:52’s accelerometer, the ESP32-CAM input, and the ultrasonic sensor. The filter smooths and combines noisy sensor readings to produce a more reliable representation of gesture motion and proximity context. This is especially useful in real-world scenarios where movement may be fast or shaky.

## Gesture Recognition – MediaPipe & OpenCV

Gesture recognition is implemented using the MediaPipe framework in combination with OpenCV. The system uses a USB camera to capture real-time video frames, which are processed using MediaPipe's hand and pose detection pipelines. Based on key landmark positions extracted from the frame, hand gestures such as "left", "right", "go", and "stop" are classified using simple geometric rules and spatial thresholds.

MediaPipe provides lightweight, efficient pose and hand tracking suitable for real-time inference on embedded systems like the Raspberry Pi 4B. OpenCV is used for camera capture, preprocessing, and visual overlay of tracking results.

- Frameworks: MediaPipe + OpenCV
- Input: Real-time image frames (captured from USB camera)
- Processing: Landmark detection (hand and pose keypoints)
- Output: Gesture label (left, right, go, stop)


## Proximity Alert Logic – Thresholding

A simple rule-based proximity alert system is implemented using distance readings from the ESP32-CAM. If the measured distance between the vehicle and the traffic officer drops below 2 meters, the system triggers a safety alert via the speaker and the M5Core2 display. This logic acts as a fail-safe to prevent collisions between the autonomous vehicle and the traffic officer.

## Servo Control – Gesture-to-Motion Mapping

Each classified gesture is mapped to corresponding servo motor angles on the pan-tilt kit to simulate vehicle behaviour.
