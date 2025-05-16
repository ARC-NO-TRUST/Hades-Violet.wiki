### Hardware Architecture Diagram
![Hardware Architecture Diagram drawio (4)](https://github.com/user-attachments/assets/771a731c-837f-478e-b199-767c24cf1243)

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
| **Thingy:52**     | BLE sensor node providing 3-axis accelerometer data         |
| **USB Camera**     | Captures images for gesture recognition and transmits to base node via UART   |
| **nRF52840 DK**   | BLE node that hosts pan-tilt kit and speaker        |
| **Raspberry Pi 4B** | Central controller and AI inference engine (runs gesture recognition model) |
| **AWR1843BOOST mmWave Radar**  | Measures proximity of the officer for safety alerts                          |
| **Servo Motors (Pan/Tilt Kit)** | Simulates vehicle steering and movement using PWM control     |
| **PAM8302 Analog Speaker** | Provides proximity alert sound when vehicle is too close                     |
| **M5Core2**       | Displays gesture classification result and distance alert graphically over BLE           |
