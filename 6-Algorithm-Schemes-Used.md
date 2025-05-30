## Gesture Recognition – MediaPipe & OpenCV

Gesture recognition is implemented using the MediaPipe framework in combination with OpenCV. The system uses an ESP32-CAM to capture real-time video frames, which are processed using MediaPipe's hand and pose detection pipelines. Based on key landmark positions extracted from the frame, hand gestures such as "left", "right", "go", and "stop" are classified using simple geometric rules and spatial thresholds.

MediaPipe provides lightweight, efficient pose and hand tracking suitable for real-time gesture recognition on embedded systems like the Raspberry Pi 4B. OpenCV is used for camera capture, preprocessing, and visual overlay of tracking results.

- Frameworks: MediaPipe + OpenCV
- Input: Real-time image frames (captured from ESP32-CAM)
- Processing: Landmark detection (hand and pose keypoints)
- Output: Gesture label (left, right, go, stop)

## Proximity Alert Logic – Thresholding

A simple rule-based proximity alert system is implemented using distance readings from the ESP32-CAM. If the measured distance between the vehicle and the traffic officer drops below 2 meters, the system triggers a safety alert via the speaker and the M5Core2 display. This logic acts as a fail-safe to prevent collisions between the autonomous vehicle and the traffic officer.

## Servo Control – PID Tracking + Gesture-to-Motion Mapping

One pan-tilt kit used to track the traffic officer is dynamically controlled using a PID controller, which ensures the ESP32-CAM and ultrasonic sensor stay centered on the officer’s position for accurate gesture recognition and distance measurement. The PID controller adjusts the pan and tilt angles in real time based on the officer's offset within the camera frame.

In parallel, each recognised gesture is mapped to predefined servo angles on a second pan-tilt kit to simulate vehicle behaviour, such as turning or stopping. This mapping is also reflected visually on the M5Core2 display and the RGB LED.