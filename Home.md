# Hades - Violet

## **CSSE4011 – Advanced Embedded Systems Project**  
## **Semester 1, 2025**  

**Team Members:**  
- Hao Wu - 46129495  
- Ryan Liu - 46936095  
- Jiahong He - 47315389

Welcome to the project wiki for **Hades - Violet**, a smart traffic gesture recognition system designed for autonomous vehicles operating in non-standard traffic scenarios.

# 1 Project and Scenario Description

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

# 2 Deliverables and KPIs

| Deliverable                  | Key Performance Indicator (KPI)                                                                 |
|-----------------------------|--------------------------------------------------------------------------------------------------|
| 1. Accurate Gesture Recognition | Achieve at least 80% classification accuracy on a test set of four predefined gestures (left, right, stop, go) when the traffic officer is in front of a white background. |
| 2. Proximity Alert System    | mmWave radar triggers a speaker alert within 2 meters of the officer, with a maximum tolerance error of 0.5 meters. |
| 3. M5Core2 BLE Display Output | Interpreted gesture correctly displayed and proximity information displayed graphically.       |
| 4. Grafana Dashboard Visualisation | Real-time display of gesture classifications and radar distance readings with an update rate every 5s. |
| 5. Servo Motors Output       | Interpreted gesture correctly outputted on the pan-tilt kit.                                     |


---

# 3 System Overview

Figure 1: Hardware Architecture Diagram  
Figure 2: Software Implementation Diagram

---

# 4 Sensor Integration

The system integrates three primary sensors:

• **Thingy:52 Accelerometer** — Provides 3-axis accelerometer readings. This data captures hand and arm movements of the traffic officer and is transmitted via BLE to the Raspberry Pi 4B for gesture recognition.

• **USB Camera** — Captures real-time visual input for gesture classification. Image frames are processed by the Raspberry Pi 4B using a CNN-based model (MobileNetV2) to detect visual traffic control gestures.

• **AWR1843 mmWave Radar** — Measures the distance between the vehicle and the officer. This proximity data is used for safety alerts and to validate gesture context.

Sensor data is fused at the feature level using a Kalman Filter, allowing the system to correlate motion, visual, and distance data. This multi-modal integration improves accuracy and robustness under real-world conditions such as occlusion, movement, and environmental noise.

---

# 5 Wireless Network Communication or IoT Protocols/Web Dashboards


---

# 6 Algorithm Schemes Used

1. **Sensor Fusion with Kalman Filter**  
This algorithm combines data from the Thingy:52 IMU (accelerometer), USB camera, and mmWave radar to enhance gesture recognition accuracy. A Kalman Filter is used to fuse and smooth motion and position estimates, improving reliability in the presence of sensor noise. The filtered IMU motion data is combined with visual input and distance readings to cross-validate gestures and reduce false detections in dynamic or low-visibility conditions.

2. **Machine Learning – Gesture Recognition**  
The core model used is MobileNetV2, a lightweight Convolutional Neural Network (CNN) architecture optimized for embedded devices. Classifies visual hand gestures Stop, Turn Left, Turn Right, Go Forward based on camera input. MobileNetV2 is selected for its excellent balance between accuracy and computational efficiency, making it ideal for real-time inference on the Raspberry Pi 4B.

3. **PID Control – Pan/Tilt Servo Stabilization**  
A Proportional-Integral-Derivative (PID) controller is used to smoothly adjust the tilt angle (and optionally pan). The input is the positional error between the expected and actual location of the traffic officer within the camera frame. The output is a corrective servo signal to maintain center alignment and reduce jitter or overshoot.

4. **Proximity Alert Logic**  
A simple rule-based thresholding algorithm is employed to monitor the distance between the vehicle and the traffic officer using the mmWave radar. If the measured distance drops below a safety threshold (e.g., 0.5 meters), the system triggers a proximity alert via an onboard speaker and M5Core2 display. This ensures immediate driver awareness and enhances system safety.

---



# 7 DIKW Pyramid Abstraction

![DIKW Plot](https://github.com/user-attachments/assets/ebb08208-9806-4b76-9bfb-c011eeed0178)

---

# 8 Project Software/Hardware Management
<img width="1314" alt="Screenshot 2025-05-16 at 9 21 47 am" src="https://github.com/user-attachments/assets/6bbdf76c-8c09-448e-9255-61cfb4a0e07d" />


![Screenshot 2025-05-15 at 8 22 42 pm](https://github.com/user-attachments/assets/68bfbbe2-fac3-4860-8867-9c108595e022)


