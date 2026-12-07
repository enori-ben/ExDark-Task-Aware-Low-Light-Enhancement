# Task-Aware Low-Light Image Enhancement for Robust Object Detection

**Subject 5.22 — Computer Vision Mini-Research Project**

This project investigates whether illumination-adaptive enhancement improves object detection in low-light scenes more reliably than applying a fixed enhancement strength.

## Research question

> Do simple illumination-adaptive enhancement strategies improve detection more reliably than fixed enhancement?

## Method

The experiment uses the ExDark low-light object-recognition dataset and compares three input conditions with the **same frozen COCO-pretrained YOLOv8n detector**:

1. **Original:** unmodified ExDark images.
2. **Fixed enhancement:** Retinexformer enhancement at full strength (`α = 1`).
3. **Adaptive enhancement:** blend the enhanced image with the original using a strength selected from mean grayscale brightness:
   - Low brightness: `α = 1.0`
   - Medium brightness: `α = 0.5`
   - High brightness: `α = 0.2`

The blend is:

\[
I_{out} = \alpha E + (1-\alpha)I
\]

where `I` is the original image and `E` is the Retinexformer output.

The detector is kept frozen; it is not trained or fine-tuned on ExDark. Retinexformer is the image-enhancement network, while YOLOv8n performs object detection.

## Main reported test results

| Condition | mAP@0.5 | Recall | False positives | Time (ms/image) |
|---|---:|---:|---:|---:|
| Original | 0.5480 | 0.5372 | 1,895 | 11.8 |
| Fixed Retinexformer | 0.5122 | 0.5020 | 1,808 | 318.3 |
| Adaptive Retinexformer | 0.5143 | 0.5053 | 1,835 | 319.3 |

On the recorded test results, the original-image baseline achieved the highest overall mAP@0.5 and recall. Adaptive enhancement was close to fixed enhancement; the reported paired-bootstrap confidence interval for their mAP difference included zero. Enhancement therefore did not improve detection uniformly, which highlights the importance of evaluating image enhancement using downstream detection metrics.

See [`exdark_english_report.pdf`](exdark_english_report.pdf) for the full experimental report, analysis, and limitations.

## Repository contents

- `ExDark_TaskAware_Enhancement.ipynb` — end-to-end Google Colab notebook, including dataset preparation, Retinexformer inference, frozen YOLOv8n evaluation, ablations, statistical analysis, and visualizations.
- `exdark_english_report.pdf` — concise experimental report.

## Run in Google Colab

1. Open the notebook in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU** (or another CUDA GPU if available).
3. Run the notebook cells from top to bottom.
4. When prompted, authorize Google Drive access. The notebook stores persistent artifacts under `MyDrive/low_light_transformer` and uses local Colab storage for working data.
5. The notebook downloads the ExDark image and annotation archives using the source IDs recorded in the notebook, verifies data artifacts, and rebuilds intermediate files as needed.

A GPU is strongly recommended. Runtime, memory, and download requirements depend on the Colab session and available storage.

## Dataset and model notes

- **ExDark** provides low-light images and object annotations across 12 categories.
- **Retinexformer** uses pretrained LOL-v1 enhancement weights.
- **YOLOv8n** uses COCO-pretrained weights and remains frozen during evaluation.
- LOL-v1 is an image-enhancement benchmark; ExDark is used here for downstream object-detection evaluation. They serve different roles.

Please follow the original dataset and model repository terms when downloading or using their resources. This repository does not redistribute the ExDark dataset or pretrained model weights.

## Reproducibility and limitations

- The notebook records configuration, split information, model revision/checkpoint hashes, metrics, and generated analysis artifacts.
- The adaptive rule uses image brightness only and does not use object labels.
- The report's results are specific to the recorded test split, detector, class mapping, confidence threshold, and evaluation setup.
- The experiment uses one detector and one enhancement model; COCO-to-ExDark class mapping and domain transfer from LOL-v1 to ExDark are limitations.
- Enhancement can improve perceived visibility without improving object detection.

## Authors

- Ben Attous Nour Eldine
- Ben Amor Salmane

## License

No software license is specified in this repository yet. Unless a license is added, standard copyright applies to the original project files. Dataset and pretrained-weight terms remain separate.
