# DeepTrack: Real-Time Multi-Object Tracking with Deep Learning

![Pipeline Demo](assets/demo.mp4)

---

## Overview

Designed and implemented a deep learning-based multi-object tracking system using YOLO for detection and a hybrid association approach combining appearance features (via a Siamese network) and motion modeling. Implemented a Hungarian algorithm-driven cost matrix combining IoU, motion (Sanchez-Matilla linear cost), shape (Yu exponential cost), and cosine similarity thresholds (IoU ≥ 0.3, feature ≥ 0.2). Leveraged PyTorch, OpenCV, and SciPy to process video streams in real time, generating annotated outputs with persistent object trajectories. Demonstrated end-to-end integration of detection, feature learning, and optimization for real-world tracking.
---
