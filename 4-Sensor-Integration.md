The system integrates three primary sensors:

• **Thingy:52 Accelerometer** — Provides 3-axis accelerometer readings. This data captures hand and arm movements of the traffic officer and is transmitted via BLE to the Raspberry Pi 4B for gesture recognition.

• **ESP-32 CAM** — Captures real-time visual input for gesture classification. Image frames are processed by the Raspberry Pi 4B using a MediaPipe and OpenCV recognition model to detect visual traffic control gestures.

• **HC-SR04 Ultrasonic Sensor** — Measures the distance between the vehicle and the officer. This proximity data is used for safety alerts and to validate gesture context.

Sensor data is fused at the feature level using a Kalman Filter, allowing the system to correlate motion, visual, and distance data. This multi-modal integration improves accuracy and robustness under real-world conditions such as occlusion, movement, and environmental noise.
