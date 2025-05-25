## Network Topology

The system includes the **Raspberry Pi 4B** acting as the central processing and communication hub. Peripheral sensor nodes — such as the Thingy:52, ESP32-CAM, and ultrasonic sensor — transmit their data to the Pi for AI inference. Actuation nodes like the nRF52840 DK and M5Core2 receive gesture outputs and visual feedback via BLE. Web dashboard data is logged locally and visualised through Grafana.

## Communication Protocols

| **Source**         | **Destination**       | **Protocol**                 | **Purpose**                                      |
|--------------------|------------------------|------------------------------|--------------------------------------------------|
| Thingy:52          | Raspberry Pi 4B        | Bluetooth Low Energy (BLE)   | Transmit accelerometer data         |
| ESP32-CAM| Raspberry Pi 4B        | UART         | Send captured image data for gesture inference   |
| HC-SR04 Ultrasonic Sensor       | Raspberry Pi 4B        | Bluetooth Low Energy (BLE)  | Provide proximity data                           |
| Raspberry Pi 4B    | nRF52840 DK             | Bluetooth Low Energy (BLE)        | Send gesture result and proximity info           |
| Raspberry Pi 4B    | InfluxDB (local)        | UART                         | Log gesture and distance data                    |
| InfluxDB (docker)  | Grafana Dashboard (docker)     | Internal Docker networking | Visualise data                                   |
| nRF52840 DK        | Servo Motors / Speaker  | PWM                          | Actuate based on interpreted gestures            |
| nRF52840 DK        | M5Core2                 | Bluetooth Low Energy (BLE)   | Broadcast gesture and proximity data             |

## Message Protocol Diagram

![Message Protocol drawio](https://github.com/user-attachments/assets/35e34e68-ac00-4118-99ee-f1543d94e0b8)

## Web Dashboard Integration (Docker-Hosted)
The Grafana dashboard is hosted on the PC using Docker, alongside a Docker container for InfluxDB. Gesture recognition results and proximity data are streamed into InfluxDB from the Raspberry Pi over UART to the PC. Grafana is connected to this database using Docker’s internal networking and auto-refreshes every 5 seconds.

The dashboard displays:
* Classified gestures
* Proximity readings