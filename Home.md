# Hades - Violet

## **CSSE4011 – Advanced Embedded Systems Project**

### Team Members:
- Hao Wu - 46129495  
- Ryan Liu - 46936095  
- Jiahong He - 47315389

## Smart Traffic Officer Gesture Recognition System for Autonomous Vehicles with Embedded AI
Welcome to the project wiki for **Hades - Violet**, a smart traffic officer gesture recognition system designed for autonomous vehicles operating in non-standard traffic scenarios.

Manual traffic control scenarios will be addressed by detecting hand gestures from a traffic officer using sensor data from a wearable Nordic Thingy:52. Accelerometer data will be fused with camera and ultrasonic sensor input on a Raspberry Pi to classify gestures in real-time using machine learning. Recognised gestures and proximity alerts will be displayed on an M5Core2, vehicle movements will be executed on a pan-tilt servo system, and a speaker will provide proximity indication. A Grafana dashboard will visualise system output for monitoring and analysis.

## Team Member List and Roles

| Name        | Student ID | Roles and Responsibilities |
|-------------|------------|-----------------------------|
| **Hao Wu**      | 46129495   | - Setup & configure BLE communication on Thingy:52 and Raspberry Pi<br>- Setup Accelerometer and ultrasonic sensor<br>- Configure BLE Sender Thread on Thingy:52 and Raspberry Pi<br>- Configure ultrasonic sensor processing on Raspberry Pi<br>- Integrate BLE Sender and Accelerometer on Thingy:52<br>- Involved in full system integration<br>- Participated in bug fixing and testing |
| **Ryan Liu**    | 46936095   | - Setup BLE on nrf52840 board<br>- Setup Server motor, Speaker and Grafana dashboard<br>- Configure Dashboard Sender, BLE Listener on nrf52840, Servo Motor & Proximity Speaker control threads<br>- Integrate Servo Motor, Proximity Speaker & BLE Listener on nrf52840<br>- Involved in full system integration<br>- Participated in bug fixing and testing |
| **Jiahong He**  | 47315389   | - Setup USB Camera, M5Core2 UI and M5Core2 BLE<br>- Configure Camera processing and gesture recognition on Raspberry Pi using MediaPipe and OpenCV<br>- Configure BLE Listener on M5Core2<br>- UI Thread (M5Core2) and Gesture Inference Thread<br>- Involved in full system integration<br>- Participated in bug fixing and testing |
