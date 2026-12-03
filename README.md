# GraspSeg — YOLO11n-seg for Robot Grasping (OCID)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Ultralytics%20YOLO11-EE4C2C?logo=pytorch&logoColor=white)
![Three.js](https://img.shields.io/badge/3D%20Simulation-Three.js-000000?logo=three.js&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-OCID-22c55e)

**GraspSeg** is an end-to-end robotic vision and grasp-planning pipeline built for cluttered tabletop manipulation using the **Object Clutter Indoor Dataset (OCID)**. It pairs lightweight deep instance segmentation (`YOLO11n-seg`) with geometric Principal Component Analysis (PCA) grasp pose estimation, proximity-based pick ranking, and an interactive 3D web-based robotics simulation.

---

## Overview

In dense, partially overlapping tabletop scenes, classical computer-vision segmentation pipelines frequently over-segment objects, introduce false positives, and misalign parallel-jaw grippers. **GraspSeg** addresses this by combining:

1. **Instance Segmentation (`YOLO11n-seg`):** Extracts clean, pixel-level masks and contours for cluttered everyday objects (mugs, bowls, boxes, bottles, cans, and tools) in real time on CPU hardware, alongside an interactive click-to-segment workflow inspired by SAM 2.1.
2. **PCA Grasp Pose Estimation:** Computes each segmented object's centroid and major/minor principal axes via PCA, aligning a two-finger parallel-jaw gripper across the minor axis to derive grasp yaw angle and jaw opening width (validated with the Cornell Grasp Metric).
3. **Proximity-Based Pick Ranking:** Sorts valid grasp candidates (`#1`, `#2`, `#3`, …) by Euclidean distance from the robot manipulator base to generate an ordered, efficient pick sequence.
4. **Interactive 3D Web Simulation:** A self-contained Three.js manipulation cell featuring an overhead RGB-D gantry rig, a 6-DOF collaborative robot arm with a parallel-jaw gripper, live confidence threshold filtering, and animated pick-and-place execution.

---

## Benchmark Results (OCID Evaluation)

| Metric | Classical CV (Felzenszwalb) | YOLO11n-seg + PCA | Improvement |
| :--- | :---: | :---: | :---: |
| **Segmentation Accuracy** | 0.193 (F1@0.5) | **0.990** (Mask mAP50) | High-precision instance isolation |
| **Mean IoU** | 0.177 | **0.903** | **5.1×** higher mask overlap |
| **Grasp Success Rate** | 13.3% | **63.3%** | **4.8×** higher grasp reliability |
| **CPU Inference Latency** | 483.4 ms | **157.8 ms** | **3.1×** faster execution |

---

## Interactive 3D Web Simulation

The repository includes `graspseg_simulation.html`, a zero-install browser simulation built with Three.js and OrbitControls.

### Features
- **Pipeline Mode Switcher:** Toggle live between **YOLO11n-seg + PCA**, **Classical CV Baseline**, **Click-to-Segment (SAM 2.1)**, and **Raw RGB-D Feed**.
- **Live Telemetry & Controls:** Adjust the confidence threshold (`0.25–0.85`), toggle 3D segmentation masks/PCA axes/camera frustum, and inspect individual object grasp metrics (yaw, jaw width, Cornell pass/fail).
- **6-DOF Pick-and-Place:** Click **Run Pick Sequence** or **Pick Selected** to watch the robot arm align its wrist to the PCA minor axis, grasp objects in ranked order, and place them into the side bin.

### Running Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Atharv-05/graspseg-robot-vision.git
   cd graspseg-robot-vision
   ```
2. Open `graspseg_simulation.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

*(Optional: Once GitHub Pages is enabled in **Settings → Pages** for the `main` branch, the live simulation will be accessible at `https://atharv-05.github.io/graspseg-robot-vision/graspseg_simulation.html`.)*

---

## Tech Stack

- **Vision & ML:** Python, PyTorch, Ultralytics YOLO11 (`YOLO11n-seg`), OpenCV, NumPy, scikit-image
- **Grasp Planning:** Principal Component Analysis (PCA), Cornell Grasp Metric
- **3D Web Simulation:** HTML5, Tailwind CSS, Three.js, OrbitControls
- **Dataset:** Object Clutter Indoor Dataset (OCID)

---

## Author

**Atharv** — [GitHub Profile](https://github.com/Atharv-05)
Submitted by 
Atharv Vashisht 102309026
Agrim Mehta 102309060
Pranay Gupta 102309025
Idhant Mehta 102323064
