### Hardware Architecture Diagram
![Hardware Architecture Diagram drawio (3)](https://github.com/user-attachments/assets/4874c7a4-3fee-40c8-b80a-6bb27420a218)

### Software Implementation Diagram
![Software Implementation Flow Chart (1) drawio](https://github.com/user-attachments/assets/e1cca111-222e-4aea-bf70-91b96ccab97b) 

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
