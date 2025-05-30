## Network Topology

The system includes the **Raspberry Pi 4B** acting as the base node and the central processing hub. Sensor nodes — such as the Thingy:52 mobile node, ESP32-CAM, and ultrasonic node — transmit their data to the Raspberry Pi for gesture recognition. The M5Core2 display and the nRF52840dk actuator node receive gesture and distance data via BLE. This data is also visualised on the Grafana web dashboard.

## Communication Protocols

| **Source**              | **Destination**              | **Protocol**                 | **Purpose**                                              |
|-------------------------|------------------------------|------------------------------|----------------------------------------------------------|
| Thingy:52 (mobile node) | Raspberry Pi 4B              | Bluetooth Low Energy (BLE)   | Transmit accelerometer data                              |
| ESP32-CAM               | Raspberry Pi 4B              | MQTT                         | Sends captured image data for gesture recognition        |
| nRF52840dk (ultrasonic node) | Raspberry Pi 4B         | Bluetooth Low Energy (BLE)   | Provide proximity data from ultrasonic sensor            |
| Raspberry Pi 4B         | M5Core2                      | Bluetooth Low Energy (BLE)   | Transmit gesture and proximity data                      |
| Raspberry Pi 4B         | nRF52840 DK (actuators node) | Bluetooth Low Energy (BLE)   | Send gesture result and proximity data to actuators      |
| Raspberry Pi 4B         | `bridge.js` (Node.js script on PC) | MQTT                         | Transmit gesture and distance data                       |
| `bridge.js`             | InfluxDB (Docker)            | HTTP                         | Log gesture and distance data                            |
| Grafana (Docker)        | InfluxDB (Docker)            | Internal Docker networking   | Visualise data using Flux queries                        |
| PC        | nRF52840 DK (actuators node)            | UART  | Send shell/logging commands                        |

## Message Protocol Diagram

![Message Protocol (1) drawio](https://github.com/user-attachments/assets/0bbb3d0b-7d73-41e6-8e6f-d224bc4867c5)

## Web Dashboard Integration (Docker-Hosted)

The Grafana dashboard is hosted on a PC using Docker, alongside an InfluxDB container for data storage. Gesture recognition results and proximity data are first transmitted via MQTT from the Raspberry Pi to a Node.js script (`bridge.js`), which parses and forwards the data to InfluxDB using HTTP POST requests.

Grafana connects to InfluxDB using Docker’s internal networking and visualises the data using Flux queries. The dashboard auto-refreshes every 5 seconds to display live updates.

The dashboard displays:
* Classified gestures
* Real-time proximity readings
