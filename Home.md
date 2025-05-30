# Hades - Violet

## **CSSE4011 – Advanced Embedded Systems Project**

### Team Members:
- Hao Wu - 46129495  
- Ryan Liu - 46936095  
- Jiahong He - 47315389

## Smart Traffic Officer Gesture Recognition System for Autonomous Vehicles with Embedded AI
Welcome to the project wiki for **Hades - Violet**, a smart traffic officer gesture recognition system designed for autonomous vehicles operating in non-standard traffic scenarios.

Autonomous vehicles often struggle in manual traffic scenarios such as roadworks or emergencies where human officers use hand gestures to direct traffic. This project introduces a smart gesture recognition system powered by embedded AI to interpret these hand gestures. The system assists autonomous vehicles by recognising four key gestures: **left**, **right**, **stop**, and **go**.

Accelerometer data from a Thingy:52 worn by the officer and live video from an ESP32-CAM are transmitted to a Raspberry Pi on the autonomous vehicle, where embedded AI recognises four traffic gestures. The ESP32-CAM and an ultrasonic sensor are mounted on a pan-tilt kit, which a PID controller controls to keep the officer centred in view. The ultrasonic sensor measures distance, triggering a speaker alert if the officer is too close. A second pan-tilt kit simulates the vehicle's response to recognised gestures, while a Grove RGB LED provides visual indication of the gesture. Gesture and proximity data are also displayed on an M5Core2 viewer and dashboard.

## Team Member List and Roles

| Name        | Student ID | Roles and Responsibilities |
|-------------|------------|-----------------------------|
| **Hao Wu**      | 46129495   | - Setup & configure BLE communication on Thingy:52 and Raspberry Pi<br>- Setup Accelerometer and Grove Chainable RGB LED<br>- Configure BLE Sender Thread on Thingy:52 and Raspberry Pi<br>- Configure ultrasonic sensor and accelerometer processing on Raspberry Pi<br>- Configure BLE packets to be sent to actuators<br>- Integrate BLE Sender and Accelerometer on Thingy:52<br>- Involved in full system integration<br>- Participated in bug fixing and testing |
| **Ryan Liu**    | 46936095   | - Setup BLE on nrf52840 boards for actuator and ultrasonic nodes<br>- Setup Camera and Motor Pan-tilt kits, Speaker and Grafana dashboard<br>- Setup ultrasonic sensor and BLE Sender on ultrasonic node<br>- Configure Dashboard Sender, BLE Listener on nrf52840, Servo Motor & Proximity Speaker control threads on actuator node<br>- Configure file logging using LittleFS and shell commands for actuator node<br>- Integrate Servo Motor, Proximity Speaker, RGB LED & BLE Listener on actuator node<br>- Involved in full system integration<br>- Participated in bug fixing and testing |
| **Jiahong He**  | 47315389   | - Setup ESP32-CAM, M5Core2 UI and M5Core2 BLE<br>- Configure Camera processing and gesture recognition on Raspberry Pi using MediaPipe and OpenCV<br>- Setup PID controller on Raspberry Pi for traffic officer centering in camera frame<br>- Configure BLE Listener on M5Core2<br>- UI Thread (M5Core2) and Gesture Inference Thread<br>- Involved in full system integration<br>- Participated in bug fixing and testing |
