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
