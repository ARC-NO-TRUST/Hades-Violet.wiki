Autonomous vehicles often struggle in non-standard traffic scenarios, such as during road-works or emergency situations where human officers manually direct traffic. This project aims to bridge that gap by designing a smart traffic gesture recognition system using embedded AI.

In this system:

A traffic officer wears a Nordic Thingy:52, acting as the mobile node, transmitting accelerometer data via BLE.

A Raspberry Pi 4B board is mounted on an autonomous vehicle (base node) and performs real-time gesture recognition using an ESP32-CAM, ultrasonic sensor, and the received accelerometer data.

Recognised gestures (e.g. ”left”, ”right”, ”stop”, ”go forward”) and proximity data are sent over BLE to be viewed graphically on an M5Core2 display. This data is also sent to an nrf52840dk board that has a pan-tilt kit and speaker connected. The pan-tilt kit is used to simulate the vehicle’s movements based on the received gesture, while the speaker gives proximity alerts if the vehicle comes too close to the traffic officer.

For vehicle movement simulated using the pan-tilt kit and displayed on the M5Core2:
* If the interpreted gesture is **left**, the pan servo motor will rotate until it is facing to the left to simulate the car turning left. The tilt servo motor will tilt down to simulate the car pedal being pressed. The M5Core2 will display the text 'LEFT'.

* If the interpreted gesture is **right**, the pan servo motor will rotate until it is facing to the right to simulate the car turning right. The tilt servo motor will tilt down to simulate the car pedal being pressed. The M5Core2 will display the text 'RIGHT'.

* If the interpreted gesture is **go forward**, the tilt servo motor will tilt down to simulate the car pedal being pressed. The pan servo motor will also rotate until it is centred to simulate the car steering wheel returning to the centre point. The M5Core2 will display the text 'GO'.

* If the interpreted gesture is **stop**, the tilt servo motor will tilt up to simulate the car pedal being released. The pan servo motor will also rotate until it is centred to simulate the car steering wheel returning to the centre point. The M5Core2 will display the text 'STOP'.

For the proximity alert system done using the speaker and the M5Core2:
* If the traffic officer is <2m from the ultrasonic sensor, the speaker will play an audible buzz every 1s. The M5Core2 will display three green bars to visualise the distance.
* If the traffic officer is <1m from the ultrasonic sensor, the speaker will play an audible buzz every 0.5s. The M5Core2 will display three yellow bars to visualise the distance.
* If the traffic officer is <0.5m from the ultrasonic sensor, the speaker will play an audible buzz every 0.2s. The M5Core2 will display three red bars to visualise the distance.

A Grafana dashboard logs and displays gestures and proximity data for monitoring and analysis.

This solution enhances safety for autonomous vehicles navigating zones with manual traffic control.

## Gestures

| Left | Right | Go Forward | Stop |
|------|-------|------------|------|
| <img width="150" alt="Left Command" src="https://github.com/user-attachments/assets/b73978ae-e667-4052-a4f6-988e484c026a" /> | <img width="150" alt="Right Command" src="https://github.com/user-attachments/assets/cb65869f-f138-4d33-b41e-ffba7e5688b3" /> | <img width="150" alt="Go Forward Command" src="https://github.com/user-attachments/assets/42f3a443-6cd4-4ec4-8e26-d4b36d10c593" /> | <img width="150" alt="Stop Command" src="https://github.com/user-attachments/assets/48bbf663-522e-4542-b874-f41a65df54cb" /> |

