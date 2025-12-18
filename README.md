# 🎯 Dual-Model Real-Time Detection of Persons and Handguns Using Enhanced YOLOv8 with SE Attention Mechanisms

## 📌 Overview

This repository presents a **real-time surveillance system** designed to **simultaneously detect persons and handguns** in live video streams using an enhanced **YOLOv8-based dual-model framework**. The system integrates a **pre-trained person detection model** (trained on the COCO dataset) with a **custom fine-tuned handgun detection model**, enhanced using **additional CNN layers** and **Squeeze-and-Excitation (SE) attention mechanisms**.

The proposed approach improves the detection of **small, partially occluded, and low-visibility firearms** while maintaining **real-time performance (~28 FPS)**. This makes the system suitable for **high-security environments**, such as public surveillance, law enforcement monitoring, and threat detection systems.

---

## 🎯 Objectives

* To develop a **dual-model object detection framework** for real-time surveillance
* To accurately detect **persons and handguns simultaneously**
* To enhance small-object detection using **SE attention mechanisms**
* To achieve **high accuracy with real-time performance**
* To support deployment in **security-critical environments**

---

## ✨ Key Features

* 🧍 **Person Detection** using COCO-pretrained YOLOv8
* 🔫 **Handgun Detection** using a custom fine-tuned YOLOv8 model
* 🧠 **Squeeze-and-Excitation (SE) Attention** for feature refinement
* 🧩 **Enhanced CNN Layers** for improved small-object detection
* ⚡ **Real-Time Processing (~28 FPS)**
* 🎥 **Live Webcam and Video Stream Support**
* 📦 **High Accuracy with Minimal False Positives**

---

## 🧠 System Architecture

The system follows a **dual-model detection pipeline**:

1. **Video Input Acquisition**

   * Live webcam feed or video stream

2. **Frame-by-Frame Processing**

   * Each frame processed independently

3. **Person Detection Model**

   * YOLOv8 (COCO-pretrained)
   * Detects humans with high generalization

4. **Handgun Detection Model**

   * YOLOv8 fine-tuned on custom handgun dataset
   * Enhanced with CNN layers + SE attention

5. **Detection Fusion**

   * Outputs merged for visualization

6. **Visualization**

   * 🟩 Green bounding boxes → Persons
   * 🟥 Red bounding boxes → Handguns
   * Confidence scores displayed

---

## 🛠️ Technologies Used

* **Programming Language:** Python
* **Framework:** PyTorch
* **Object Detection:** YOLOv8 (Ultralytics)
* **Attention Mechanism:** Squeeze-and-Excitation (SE)
* **Computer Vision:** OpenCV
* **Datasets:**

  * COCO Dataset (Person Detection)
  * Custom Handgun Dataset (YOLO format)

---

## 📊 Model Training Details

### 🔹 Handgun Detection Model

* Base Model: YOLOv8n
* Input Resolution: 640 × 640
* Epochs: 25
* Batch Size: 16
* Learning Rate: 0.001
* Optimizer: Adam
* Dataset Split: 80% Training / 20% Validation

### 🔹 Architectural Enhancements

* Additional CNN layers (64 → 256 channels)
* Batch Normalization
* ReLU Activation
* SE Attention Block for channel-wise feature recalibration

---

## 📈 Performance Evaluation

### 🔹 Detection Accuracy

| Object   | Accuracy |
| -------- | -------- |
| Persons  | **92%**  |
| Handguns | **88%**  |

---

### 🔹 Handgun Detection Metrics

| Metric       | Value     |
| ------------ | --------- |
| Precision    | 0.73      |
| Recall       | 0.77      |
| F1-Score     | 0.72      |
| mAP@0.5      | **0.755** |
| mAP@0.5:0.95 | 0.40      |
| FPS          | ~28       |

✔ Effective in detecting small and partially occluded firearms
✔ Balanced precision-recall trade-off
✔ Suitable for real-time deployment

---

## 🖥️ Real-Time Output

* Persons highlighted with **green bounding boxes**
* Handguns highlighted with **red bounding boxes**
* Labels and confidence scores overlaid
* Operates smoothly on live webcam streams

---

## 🌍 Applications

* Intelligent surveillance systems
* Public safety monitoring
* Law enforcement threat detection
* Smart city security infrastructure
* Critical infrastructure protection

---

## 📌 Conclusion

This study demonstrates that a **dual-model YOLOv8 framework enhanced with SE attention mechanisms** can effectively detect **persons and handguns in real-time video streams**. The combination of **generalized person detection** and **specialized firearm recognition**, along with attention-based feature refinement, significantly improves detection accuracy in complex environments.

With **high detection rates and real-time performance**, the proposed system is well-suited for deployment in **high-security and safety-critical applications**.

---

## 🔮 Future Scope

* Integration of **temporal information across video frames**
* Expansion of firearm dataset for better generalization
* Deployment on **edge devices**
* Multi-weapon detection (knives, rifles, explosives)
* Transformer-based attention mechanisms

Just tell me 👍
