# Real-World Object Detection, Tracking, and Segmentation using CenterNet

This project extends the [Objects as Points (CenterNet)](https://arxiv.org/abs/1904.07850) framework to build an end-to-end detection, tracking, and segmentation pipeline optimized for real-world performance.  
It focuses on improving robustness, latency, and tracking consistency across noisy video data such as traffic footage and surveillance streams.

---

## Overview

CenterNet detects objects as points — the centers of bounding boxes — and regresses all other object attributes from that point.  
This version adds multi-object tracking and segmentation capabilities, with full evaluation on precision/recall, mAP, IDF1, and latency.

Main features:
- Center-based detection (no anchors, no NMS)
- Added segmentation head for instance masks
- Integrated tracking using appearance embeddings
- Latency and throughput profiling on CPU and GPU
- ONNX and TensorRT inference optimization
- Evaluation on COCO and MOT17 subsets

---

## Personal Contributions

- Added temporal tracking and ID assignment based on IoU and appearance embeddings  
- Implemented segmentation head for instance mask generation  
- Built a noise-robust augmentation pipeline with motion blur, occlusion, and lighting shifts  
- Added evaluation scripts for precision/recall, mAP, IDF1, and latency (P50/P95)  
- Exported and optimized inference models with ONNX and TensorRT  
- Added real-time visualization with FPS and latency overlay  

---

## Results

| Dataset | Task | Backbone | AP / FPS | IDF1 | Mean Latency (ms) | Notes |
|----------|------|-----------|----------|------|-------------------|-------|
| MOT17 (subset) | Detection + Tracking | DLA-34 | 36.9 / 50 | 78.3 | 22.4 | Baseline |
| MOT17 (subset) | Detection + Tracking + Segmentation | DLA-34 + mask head | 35.8 / 44 | 83.1 | 24.0 | Improved stability |
| COCO Val | Object Detection | ResNet-101 | 34.7 / 45 | — | — | Reference |

All metrics computed using the scripts under `eval/`.

---

## Installation

```bash
git clone https://github.com/<yourusername>/centernet-realworld.git
cd centernet-realworld
pip install -r requirements.txt
