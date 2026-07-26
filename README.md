# Automatic-crab-robort
fully autonomus robort with YOLOv11, ond object detection on resberry pi 5

# 🦀 Autonomous Crab Robot

An AI-powered, quadruped-style crab robot capable of detecting and tracking objects in real time using computer vision, and translating that detection into physical movement through coordinated servo control.

The system combines edge AI inference (YOLOv11 + NCNN) on a Raspberry Pi 5 with a microcontroller (ESP32) that drives 8 servo motors, enabling autonomous, vision-guided navigation on rough terrain.

---

## 📌 Overview

This project uses a custom-trained object detection model to identify a target object in the camera's field of view, compute its center coordinates, and send that positional data to an ESP32, which then actuates 8 servo motors (via a servo driver) to move the robot's legs toward or in response to the target.

---

## 🛠️ Hardware Used

| Component | Purpose |
|---|---|
| Raspberry Pi 5 (8GB) | Main processing unit — runs the object detection model and computes coordinates |
| ESP32 | Receives coordinate data from the Pi and drives the servo motors |
| Servo Motor Driver (PCA9685) | Controls 8 servos from the ESP32 |
| 8x Servo Motors | Actuate the crab robot's legs (quadruped-style, 2 servos per leg) |
| Pi Camera / USB Camera | Captures live video feed for object detection |

**Communication:** Raspberry Pi ↔ ESP32 over **UART**

---

## 💻 Software & Libraries

- **Python 3** — main processing script on Raspberry Pi
- **OpenCV** — image processing and bounding box visualization
- **YOLOv11 (Ultralytics)** — object detection model
- **NCNN** — optimized inference framework for running the trained model efficiently on Raspberry Pi
- **NumPy** — coordinate and array computations
- **Google Colab** — used for training the custom YOLOv11 model
- **LabelImg** — used for labeling the training dataset

---

## 🧠 How It Works

### 1. Data Collection & Labeling
- Collected a custom dataset of **2,000 images** of the target object.
- Labeled each image using the **LabelImg** annotation tool to generate bounding box coordinates in YOLO format.

### 2. Model Training
- Trained a custom **YOLOv11** object detection model on the labeled dataset using **Google Colab** (leveraging free GPU acceleration).
- Exported the trained model for lightweight, real-time deployment.

### 3. Model Deployment & Inference
- Converted the trained model to **NCNN** format for optimized, low-latency inference on the Raspberry Pi 5.
- Ran real-time object detection using **OpenCV**, drawing a bounding box around each detected object.
- Calculated the **(x, y) center coordinates** of the bounding box for each detected object.

### 4. Communication & Actuation
- The Raspberry Pi sends the computed (x, y) coordinates to the **ESP32** over a **UART** serial connection.
- The ESP32 processes this data and drives **8 servo motors** through a servo motor driver, controlling the crab robot's leg movements accordingly.

---

## 🔄 System Pipeline

```
Camera Feed → YOLOv11 (NCNN) Inference → Bounding Box + Center (x, y)
     → UART → ESP32 → Servo Driver → 8 Servo Motors → Robot Movement
```

---

## 🚀 Future Improvements

- Implement closed-loop feedback control for smoother tracking
- Add obstacle avoidance using additional sensors (ultrasonic/IR)
- Optimize inference speed further for higher FPS
- Expand dataset for improved detection accuracy across lighting conditions

---

## 📷 Demo

<img width="910" height="652" alt="image" src="https://github.com/user-attachments/assets/5d9ab53c-1422-40a4-b75d-7150273b6e4a" /><img width="654" height="486" alt="image" src="https://github.com/user-attachments/assets/2c3d791c-baba-43e5-8e88-7ca67daa83fc" />

---

## 👤 Author

**Sahil Bagde**
4th Year, Electronics and Telecommunication Engineering
Government College of Engineering, Chhatrapati Sambhajinagar (GECA)
