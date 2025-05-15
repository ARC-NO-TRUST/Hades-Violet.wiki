# Project and Scenario Description

Autonomous vehicles often struggle in non-standard traffic scenarios, such as during road-works or emergency situations where human officers manually direct traffic. This project aims to bridge that gap by designing a smart traffic gesture recognition system using embedded AI.

In this system:

A traffic officer wears a Nordic Thingy:52, acting as the mobile node, transmitting accelerometer data via BLE.

A Raspberry Pi 4B board is mounted on an autonomous vehicle (base node) and performs real-time gesture recognition using a USB camera, mmWave radar, and the received accelerometer data.

Recognised gestures (e.g. ”left”, ”right”, ”stop”, ”go forward”) and proximity data are sent over BLE to be viewed graphically on an M5Core2 display. This data is also sent to a Disco L475 IoT1 board that has a pan-tilt kit and speaker connected. The pan-tilt kit is used to simulate the vehicle’s movements based on the received gesture, while the speaker gives proximity alerts if the vehicle comes too close to the traffic officer.

For the pan-tilt kit:

• If the interpreted gesture is **left**, the pan servo motor will rotate until it is facing to the left to simulate the car turning left. The tilt servo motor will tilt down to simulate the car pedal being pressed.

• If the interpreted gesture is **right**, the pan servo motor will rotate until it is facing to the right to simulate the car turning right. The tilt servo motor will tilt down to simulate the car pedal being pressed.

• If the interpreted gesture is **go forward**, the tilt servo motor will tilt down to simulate the car pedal being pressed. The pan servo motor will also rotate until it is centred to simulate the car steering wheel returning to the centre point.

• If the interpreted gesture is **stop**, the tilt servo motor will tilt up to simulate the car pedal being released. The pan servo motor will also rotate until it is centred to simulate the car steering wheel returning to the centre point.

A Grafana dashboard logs and displays gestures and proximity data for monitoring and analysis.

This solution enhances safety for autonomous vehicles navigating zones with manual traffic control.

---