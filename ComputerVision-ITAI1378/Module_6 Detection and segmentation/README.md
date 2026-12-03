# Module 6 – Object Detection and Segmentation

**Student Name:** Oman Malek
**Course:** ITAI 1378 – Computer Vision and AI
**Module:** 06

## Overview

This module focuses on object detection and image
segmentation using pretrained computer vision models.
The objective is to identify objects, locate them using
bounding boxes, and generate pixel-level segmentation masks.

## Learning Objectives

- Understand classification, detection, and segmentation.
- Perform object detection using YOLO11.
- Generate instance segmentation masks.
- Explore Segment Anything Model 2 (SAM 2).
- Understand confidence thresholds and NMS.
- Learn IoU, precision, recall, and mAP.

## Models Used

| Model | Purpose |
|---|---|
| YOLO11n | Object detection |
| YOLO11n-seg | Instance segmentation |
| SAM 2.1 Small | Prompt-based segmentation |
| YOLO11s | Model comparison |

## Object Detection Results

| Image | Detected Objects | Total |
|---|---|---:|
| Bus Image | 4 persons, 1 bus | 5 |
| Zidane Image | 2 persons, 1 tie | 3 |

The highest confidence score on the bus image was
94.02% for the bus.

## Segmentation Results

| Image | Segmentation Masks |
|---|---:|
| Bus Image | 6 |
| Zidane Image | 3 |

Segmentation provided more detailed object boundaries
than traditional bounding boxes.

## Confidence Threshold Experiment

I tested three confidence thresholds:

- 0.10 – Allows more potential detections.
- 0.25 – Default detection threshold.
- 0.70 – Retains higher-confidence predictions.

This experiment demonstrated the trade-off between
missing objects and producing false detections.

## SAM 2 Experiment

I combined YOLO11 and SAM 2 to create a
detect-then-segment pipeline.

YOLO11 identifies and locates objects, while SAM 2
uses the bounding boxes as prompts to generate
detailed segmentation masks.

## Bonus Experiment – Model Comparison

| Model | Detections | Average Confidence |
|---|---:|---:|
| YOLO11n | 5 | 83.7% |
| YOLO11s | 5 | 84.9% |

The larger model achieved slightly higher average
confidence but required more computational resources.

## Key Concepts

- Bounding boxes
- Instance segmentation
- Confidence scores
- Non-Maximum Suppression (NMS)
- Intersection over Union (IoU)
- Precision and recall
- Foundation models

## Tools and Technologies

- Python
- Google Colab
- Ultralytics
- YOLO11
- SAM 2
- PyTorch
- Matplotlib
- Pillow

## How to Run

1. Open the notebook in Google Colab.
2. Enable GPU acceleration if available.
3. Install the required libraries.
4. Run all code cells in sequential order.
5. Observe detection and segmentation results.
6. Compare different models and confidence thresholds.

## Module Files

- Lab_06_Oman_Malek_Detection_and_Segmentation.ipynb
- README.md

## What I Learned

I learned how object detection identifies and locates
objects, while segmentation identifies individual pixels
belonging to each object.

I also gained practical experience with pretrained
models, confidence thresholds, evaluation metrics,
and combining specialist and foundation models.

## Future Improvements

- Test models on custom images and videos.
- Explore larger YOLO models.
- Implement real-time object detection.
- Train YOLO on a custom dataset.
- Evaluate detection using labeled ground truth.

## Conclusion

Module 6 provided practical experience in object
detection and segmentation using YOLO11 and SAM 2.
These techniques provide a foundation for advanced
computer vision applications and real-world projects.
