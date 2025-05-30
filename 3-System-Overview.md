### Hardware Architecture Diagram
![Hardware Architecture Diagram drawio (10)](https://github.com/user-attachments/assets/659e568d-4154-4545-8f31-41e7f8b3b878)

### Software Implementation Diagram

#### System Overview
![Software Implementation Flow Chart (1) drawio](https://github.com/user-attachments/assets/e1cca111-222e-4aea-bf70-91b96ccab97b)

---

#### Accelerometer Thread
![accelerometer_thread_flowchart](https://github.com/user-attachments/assets/5babecaf-47a3-4418-830e-6424cf255195)

---

#### Base Station Bluetooth Receiver (bt_base.c)
![bt_base_flowchart](https://github.com/user-attachments/assets/a2c61bec-67bd-4322-8bd2-a09293ab742c)

---

#### Mobile Node BLE Advertiser (bt_mobile.c)
![bt_mobile_flowchart](https://github.com/user-attachments/assets/86b8061e-c0f8-442f-97e7-8ed1e6b2bb5c)

---

#### Display Device & UI Handler (viewer.c)
![viewer_flowchart](https://github.com/user-attachments/assets/b21b7334-acb0-47d8-b5c6-891f9898a313)



### Equipment List

| **Equipment**     | **Function**                                                                 |
|-------------------|------------------------------------------------------------------------------|
| **Thingy:52**     | Mobile node providing 3-axis accelerometer data from LIS2DH12 accelerometer        |
| **ESP32-CAM**     | Captures images for gesture recognition and transmits to base node   |
| **nRF52840 DK x2**   | Ultrasonic node providing ultrasonic data from HC-SR04 ultrasonic sensor, and actuators node controlling pan-tilt kits, PAM8302 analog speaker, and Grove Chainable RGB LED         |
| **Raspberry Pi 4B** | Base node and central controller - runs gesture recognition model and PID controller |
| **HC-SR04 Ultrasonic Sensor**  | Measures proximity of the officer for safety alerts                          |
| **Pan-Tilt Kit x2** | One simulates vehicle steering and movement, the other centres camera and ultrasonic sensor     |
| **PAM8302 Analog Speaker** | Provides proximity alert sound when vehicle is too close                     |
| **Grove Chainable RGB LED** | Provides visual indication of the received gesture                     |
| **M5Core2**       | Displays gesture classification result and distance alert graphically over BLE           |
