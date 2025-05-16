### Hardware Architecture Diagram
![Hardware Architecture Diagram drawio (3)](https://github.com/user-attachments/assets/4874c7a4-3fee-40c8-b80a-6bb27420a218)

### Software Implementation Diagram
![Software Implementation Flow Chart (1) drawio](https://github.com/user-attachments/assets/e1cca111-222e-4aea-bf70-91b96ccab97b) 

### Communication Protocols

| **Source**         | **Destination**       | **Protocol**                 | **Purpose**                                      |
|--------------------|------------------------|------------------------------|--------------------------------------------------|
| Thingy:52          | Raspberry Pi 4B        | Bluetooth Low Energy (BLE)   | Transmit accelerometer data         |
| ESP32-CAM / Arducam| Raspberry Pi 4B        | UART         | Send captured image data for gesture inference   |
| mmWave Radar       | Raspberry Pi 4B        | UART                        | Provide proximity data                           |
| Raspberry Pi 4B    | nRF52840 DK             | Bluetooth Low Energy (BLE)        | Send gesture result and proximity info           |
| Raspberry Pi 4B    | InfluxDB (local)        | UART                         | Log gesture and distance data                    |
| InfluxDB           | Grafana Dashboard       | Internal (Grafana connector) | Visualise data                                   |
| nRF52840 DK        | Servo Motors / Speaker  | PWM                          | Actuate based on interpreted gestures            |
| nRF52840 DK        | M5Core2                 | Bluetooth Low Energy (BLE)   | Broadcast gesture and proximity data             |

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
