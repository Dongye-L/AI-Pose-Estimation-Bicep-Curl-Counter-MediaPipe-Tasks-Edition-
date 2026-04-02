# AI-Pose-Estimation-Bicep-Curl-Counter-MediaPipe-Tasks-Edition-
This repository features a real-time bicep curl counter developed using the latest MediaPipe v0.10+ framework.
# AI Bicep Curl Counter (MediaPipe Tasks Edition)

This repository features a real-time bicep curl counter developed using the latest **MediaPipe v0.10+** framework. 

While inspired by the classic tutorial *AI Pose Estimation with Python and MediaPipe | Plus AI Gym Tracker Project*, this project performs a critical architectural migration. The original tutorial relies on the legacy `solutions.pose` API, whereas this implementation is built from the ground up using the modern **MediaPipe Tasks Python SDK**.

## 🎥 Live Demo
![Bicep Curl Counter Demo](./demo/mediapipe_pose_realtime_arm.gif)

---

## 🚀 Key Features
* **Modern SDK Integration**: Fully compatible with the latest `vision.PoseLandmarker` API.
* **High-Performance Tracking**: Optimized for `RunningMode.VIDEO` to ensure low-latency inference on live camera feeds.
* **Real-time Biometrics**: Calculates and renders the elbow joint angle in real-time to monitor form.
* **State Machine Logic**: Implements a robust "Up-Down" state machine to prevent false counts from partial repetitions.

## 🛠️ Technical Stack
* **Python 3.10**
* **MediaPipe Tasks SDK** (Latest Version)
* **OpenCV**: For real-time image processing and UI rendering.
* **NumPy**: Used for vector-based trigonometric calculations.

## 📐 How It Works
The system identifies the **Shoulder (Landmark 11)**, **Elbow (Landmark 13)**, and **Wrist (Landmark 15)** to calculate the inner angle $\theta$:

$$angle = \text{degrees}(\arccos(\text{clip}(\frac{\vec{ba} \cdot \vec{bc}}{|\vec{ba}| \cdot |\vec{bc}|}, -1.0, 1.0)))$$

* **Down Stage**: Angle > 160° (Arm fully extended).
* **Up Stage**: Angle < 30° (Arm fully curled).
* **Counting**: A repetition is recorded only when the state transitions from `down` to `up`.

## 💡 Modernization Notes
This project bridges the gap between old tutorials and current industry standards by:
1.  **Migrating API**: Replacing the deprecated `mp.solutions.pose` with the streamlined `vision.PoseLandmarker.create_from_options`.
2.  **Efficient Data Handling**: Utilizing the `mp.Image` wrapper for optimized frame processing.
3.  **Timestamp Synchronization**: Implementing explicit microsecond timestamp handling required for the new `VIDEO` running mode.

## 🔗 References
* **Original Project Inspiration**: [AI Pose Estimation with Python and MediaPipe](https://www.youtube.com/watch?v=06TE_U21FK4) by Nicholas Renotte.
* **Official Documentation**: [MediaPipe Pose Landmarker Guide](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker?hl=zh-cn) (Latest Tasks API).

