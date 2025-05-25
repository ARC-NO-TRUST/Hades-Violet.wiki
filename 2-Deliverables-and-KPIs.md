| Deliverable                  | Key Performance Indicator (KPI)                                                                 |
|-----------------------------|--------------------------------------------------------------------------------------------------|
| 1. Accurate Gesture Recognition | Achieve at least 90% classification accuracy on the test set of four predefined gestures (left, right, stop, go) captured in normal lighting using the USB camera, tested on seen and unseen data. |
| 2. Proximity Alert System    | Ultrasonic sensor triggers a speaker alert within 2 meters of the officer, with a maximum tolerance error of 0.2 meters. The speaker should buzz at the correct interval based on the proximity as defined in Section 1. |
| 3. M5Core2 BLE Display Output | Interpreted gesture correctly displayed and proximity information displayed graphically. The screen must update to show the correct gesture text and current distance reading using three bars based on the proximity as defined in Section 1, refreshed within 2s.      |
| 4. Grafana Dashboard Visualisation | Real-time display of gesture classifications and radar distance readings, updated every 5 seconds via InfluxDB logging and Grafana dashboard refresh. |
| 5. Servo Motors Output       | Pan-tilt servos must rotate to the correct gesture-defined angles within 1s of receiving the BLE command with minimal overshoot or jitter.   |

