Autonomous vehicles often struggle in non-standard traffic scenarios, such as during road-works or emergency situations where human officers manually direct traffic. This project aims to address this by designing a smart traffic gesture recognition system using embedded AI.

In this system:

* A traffic officer wears a Nordic Thingy:52 (**mobile node**) transmitting accelerometer data via BLE to the base node.
* An nrf52840dk board with an ultrasonic sensor connected (**ultrasonic node**) sends proximity data via BLE to the base node to monitor the distance between the autonomous vehicle and the traffic officer.
* A Raspberry Pi 4B board is mounted on an autonomous vehicle (**base node**) and performs real-time gesture recognition using embedded AI by using data from an ESP32-CAM, ultrasonic sensor, and accelerometer.
* Recognised gestures (`left`, `right`, `stop`, `go`) and proximity data are sent over BLE to be viewed graphically on an M5Core2 display. This data is also sent to an nrf52840dk board (**actuator node**) that has two pan-tilt kits, a speaker, and a Grove Chainable RGB LED connected. One pan-tilt kit is used to simulate the vehicle’s movements based on the received gesture, while the speaker gives proximity alerts if the vehicle comes too close to the traffic officer. The RGB LED is used to provide a visual indication of the received gesture. 
* The ESP32-CAM and the ultrasonic sensor are mounted on the second pan-tilt kit. A PID controller was used to ensure the traffic officer is always centred in the camera frame to process gestures and provide distance measurements.
* A Grafana dashboard displays gestures and proximity data for monitoring and analysis.

### Vehicle Movement & Display Response
| **Gesture**     | **Motor Pan-Tilt Servo Action**                          | **M5Core2 Display Text** | **RGB LED Action**                   |
|------------------|-----------------------------------------------------|----------------------|----------------------------------------|
| **Left**        | Pan: Turn left, Tilt: Tilt down (simulates pedal pressed)     | `LEFT`              | Blinking yellow (simulates turn signal)       |
| **Right**       | Pan: Turn right, Tilt: Tilt down (simulates pedal pressed)    | `RIGHT`             | Blinking blue (simulates turn signal)         |
| **Go**  | Pan: Center, Tilt: Tilt down (simulates pedal pressed)    | `GO FORWARD`        | Solid green                         |
| **Stop**        | Pan: Center, Tilt: Tilt up (simulates pedal released)   | `STOP`              | Solid red                           |

### Proximity Alert System

| **Distance to Officer** | **Speaker Output**       | **M5Core2 Display**       |
|--------------------------|---------------------------|-----------------------------|
| `< 2.0 m`               | Buzz every 1.0 s      | Shows exact distance       |
| `< 1.0 m`               | Buzz every 0.5 s      | Shows exact distance       |
| `< 0.5 m`               | Buzz every 0.2 s      | Shows exact distance       |

### Shell & File Logging Commands
The following shell commands can be used to log gesture and proximity data, and control the actuators:
- `simulate <gesture> <distance>`
  - Simulate gesture and proximity to view the output on the actuators
  - e.g. `simulate go 1.2`

- `pt <cam|motor> <args>`
  - Manual camera pan-tilt servo motor control
    - `pt cam pan <left|right|center>`
    - `pt cam tilt <up|down|center>`
  - Simulate the motor pan-tilt kit gesture response
    - `pt motor <go|stop|left|right>`

- `tone <off|on|volume <int>|distance <float>`
  - Control proximity alerts with adjustable volume and on/off control
  - Simulate a speaker response to a given distance
  - e.g. `tone volume 800`, `tone distance 1.5`, `tone off`

- `log_start / log_stop`
  - Enable or disable automatic logging of gesture and distance to file `log.txt`

- `log_read <filename>`
  - Read log file from `/lfs` filesystem

- `log_write <filename> <text>`
  - Manually write a new log entry

- `log_list`
  - Show all log files on device

- `log_rm <filename>`
  - Delete a file from `/lfs`


## Gestures

| Left | Right | Go Forward | Stop |
|------|-------|------------|------|
| <img width="150" alt="Left Command" src="https://github.com/user-attachments/assets/b73978ae-e667-4052-a4f6-988e484c026a" /> | <img width="150" alt="Right Command" src="https://github.com/user-attachments/assets/cb65869f-f138-4d33-b41e-ffba7e5688b3" /> | <img width="150" alt="Go Forward Command" src="https://github.com/user-attachments/assets/42f3a443-6cd4-4ec4-8e26-d4b36d10c593" /> | <img width="150" alt="Stop" src="https://github.com/user-attachments/assets/2cad7db1-3d1d-4c61-ae3f-a8014f7891e4" /> |


