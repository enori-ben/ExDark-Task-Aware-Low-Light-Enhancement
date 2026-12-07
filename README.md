# Task-Aware Low-Light Image Enhancement for Robust Object Detection

**Subject 5.22 — Computer Vision Mini-Research Project**

## Overview

This project investigates whether illumination-adaptive image enhancement can improve object detection in low-light environments.

It compares original images, fixed Retinexformer enhancement, and adaptive enhancement using a frozen YOLOv8n detector.

## Dataset

**ExDark — Exclusively Dark Image Dataset**

- 7,363 low-light images.
- 12 object categories.

- [Official Dataset Repository](https://github.com/cs-chan/Exclusively-Dark-Image-Dataset)
- [Research Paper](https://doi.org/10.1016/j.cviu.2018.10.010)

## Models

- **Retinexformer:** Image enhancement.
- **YOLOv8n:** Object detection (frozen COCO-pretrained model).

## Main Results

| Method | mAP@0.5 | Recall |
|---|---:|---:|
| Original | **0.5480** | **0.5372** |
| Fixed Enhancement | 0.5122 | 0.5020 |
| Adaptive Enhancement | 0.5143 | 0.5053 |

The original images achieved the best overall detection performance in the reported experiments.

## Repository Contents

- `ExDark_TaskAware_Enhancement1.ipynb` — Complete experimental notebook.
- `exdark_english_report.pdf` — Full research report, methodology, experiments, results, and analysis.

## Running the Project

1. Open the notebook in Google Colab.
2. Select a GPU runtime (T4 recommended).
3. Run the notebook cells sequentially.
4. Follow the instructions for dataset preparation.

## Authors

- **Ben Attous Nour Eddine**
- **Ben Amor Salmane**

## References

- [ExDark Dataset](https://github.com/cs-chan/Exclusively-Dark-Image-Dataset)
- [Retinexformer](https://github.com/caiyuanhao1998/Retinexformer)
- [Ultralytics YOLOv8](https://docs.ultralytics.com/)

---

*For the complete methodology, experimental setup, detailed results, visualizations, and limitations, please refer to `exdark_english_report.pdf`.*
