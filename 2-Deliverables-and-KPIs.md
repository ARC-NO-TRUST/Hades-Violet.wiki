| Deliverable                  | Key Performance Indicator (KPI)                                                                 |
|-----------------------------|--------------------------------------------------------------------------------------------------|
| 1. Accurate Gesture Recognition | Achieve at least 90% classification accuracy on the test set of four predefined gestures (left, right, stop, go) captured in normal lighting using the ESP32-CAM, tested on seen and unseen data. |
| 2. Proximity Alert System    | Ultrasonic sensor triggers a speaker alert within 2 meters of the officer. The speaker should buzz at the correct interval based on the proximity as defined in Page 1. |
| 3. PID-Based Officer Tracking | The PID controller must dynamically adjust the pan-tilt angles to keep the traffic officer centered in the ESP32-CAM frame while they move laterally.
| 4. Grafana Dashboard Visualisation | Real-time display of gesture classifications and radar distance readings, updated every 5 seconds via InfluxDB logging and Grafana dashboard refresh. |
| 5. Servo Motors Output       | Pan-tilt servos for the motor output must rotate to the correct gesture-defined angles within 2s of receiving the BLE command with minimal overshoot or jitter.   |

