The system integrates three primary sensors:

• **Thingy:52 Accelerometer** — Provides 3-axis accelerometer readings. This data captures hand and arm movements of the traffic officer and is transmitted via BLE to the Raspberry Pi 4B for gesture recognition.

• **ESP-32 CAM** — Captures real-time visual input for gesture classification. Image frames are processed by the Raspberry Pi 4B using a MediaPipe and OpenCV recognition model to detect traffic control gestures.

• **HC-SR04 Ultrasonic Sensor** — Measures the distance between the vehicle and the traffic officer, triggering safety alerts.

The accelerometer and camera are used jointly for gesture recognition, improving classification accuracy by combining motion and visual data. The ultrasonic sensor is integrated to support distance-based alerts and feedback.
