## 1. Sensor Fusion – Kalman Filter

A Kalman Filter is used to fuse data from three sources: the Thingy:52’s accelerometer, the USB camera input, and the mmWave radar. The filter smooths and combines noisy sensor readings to produce a more reliable representation of gesture motion and proximity context. This is especially useful in real-world scenarios where movement may be fast or shaky.

## 2. Machine Learning – Gesture Recognition

A Convolutional Neural Network (CNN) model is used to classify hand and body gestures captured by the USB Camera. The model architecture is based on MobileNetV2, which is lightweight and well-optimised for embedded and edge inference scenarios. The CNN is trained on gesture images (e.g., left, right, stop, go) and deployed on the Raspberry Pi 4B, where inference is performed on incoming frames. 

- Model type: MobileNetV2
- Input: JPEG image frame (downsampled for performance)
- Output: Gesture (left, right, go, stop) + confidence score

## 3. Proximity Alert Logic – Thresholding

A simple rule-based proximity alert system is implemented using distance readings from the mmWave radar. If the measured distance between the vehicle and the traffic officer drops below 2 meters, the system triggers a safety alert via the speaker and the M5Core2 display. This logic acts as a fail-safe to prevent collisions between the autonomous vehicle and the traffic officer.

## 4. Servo Control – Gesture-to-Motion Mapping

Each classified gesture is mapped to corresponding servo motor angles on the pan-tilt kit to simulate vehicle behaviour.
