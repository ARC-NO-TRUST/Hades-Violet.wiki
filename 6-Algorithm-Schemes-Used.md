1. **Sensor Fusion with Kalman Filter**  
This algorithm combines data from the Thingy:52 IMU (accelerometer), USB camera, and mmWave radar to enhance gesture recognition accuracy. A Kalman Filter is used to fuse and smooth motion and position estimates, improving reliability in the presence of sensor noise. The filtered IMU motion data is combined with visual input and distance readings to cross-validate gestures and reduce false detections in dynamic or low-visibility conditions.

2. **Machine Learning – Gesture Recognition**  
The core model used is MobileNetV2, a lightweight Convolutional Neural Network (CNN) architecture optimized for embedded devices. Classifies visual hand gestures Stop, Turn Left, Turn Right, Go Forward based on camera input. MobileNetV2 is selected for its excellent balance between accuracy and computational efficiency, making it ideal for real-time inference on the Raspberry Pi 4B.

3. **PID Control – Pan/Tilt Servo Stabilization**  
A Proportional-Integral-Derivative (PID) controller is used to smoothly adjust the tilt angle (and optionally pan). The input is the positional error between the expected and actual location of the traffic officer within the camera frame. The output is a corrective servo signal to maintain center alignment and reduce jitter or overshoot.

4. **Proximity Alert Logic**  
A simple rule-based thresholding algorithm is employed to monitor the distance between the vehicle and the traffic officer using the mmWave radar. If the measured distance drops below a safety threshold (e.g., 0.5 meters), the system triggers a proximity alert via an onboard speaker and M5Core2 display. This ensures immediate driver awareness and enhances system safety.

---