
# Final Project – PlateVision
## AI-Powered License Plate Detection and Recognition

**Student Name:** Oman Malek  
**Course:** ITAI 1378 – Computer Vision and AI  
**Project:** Final Group Project  
**Project Tier:** Tier 2 – Advanced

## Project Overview

PlateVision is an AI-powered computer vision system
designed to detect and recognize vehicle license plates
from images and security-camera footage.

This final project builds upon our midterm blueprint
by implementing a working proof of concept using YOLOv8,
OpenCV, and EasyOCR.

The system detects license plates, extracts plate
regions, attempts to recognize text, and saves the
results for review.

## Problem Statement

Security-camera footage often captures vehicles with
license plates that are difficult to identify because
of poor lighting, motion blur, camera angles, or
low-resolution images.

Manually reviewing footage can be time-consuming.

PlateVision aims to automate part of this process
using artificial intelligence and image processing.

## Implemented Solution

The final system follows this workflow:

1. Upload an image or video.
2. Detect license plates using a trained YOLOv8 model.
3. Draw bounding boxes around detected plates.
4. Crop and enlarge plate regions using OpenCV.
5. Extract candidate license plate text using EasyOCR.
6. Save annotated images, video, and prediction data.

The system also records confidence scores and video
timestamps to assist with reviewing the results.

## Tools and Technologies

- Python
- Google Colab
- YOLOv8
- OpenCV
- EasyOCR
- PyTorch
- Ultralytics
- GitHub

## Dataset Information

**Dataset:** License Plate Detection Dataset

- Total Images: 10,125
- Training Images: 7,057
- Validation Images: 2,048
- Testing Images: 1,020
- Annotation Format: YOLO

The dataset was used to develop and evaluate the
license plate detection model.

## Model Performance

| Metric | Reported Result |
|---|---:|
| Precision | 98.8% |
| Recall | 94.0% |
| mAP@50 | 96.8% |
| mAP@50–95 | 68.7% |

These detection metrics are recorded in the
repository's evaluation results.

### Demo Results

- 10 original images tested.
- 12 candidate license plate detections.
- 10 nonempty OCR readings.
- Processed video with annotated detections.
- CSV files containing predictions and confidence scores.

The OCR extraction rate on the ten-image sample
was 83.33%. This measures nonempty readings,
not the accuracy of recognized plate numbers.

## What I Learned

Through this final project, I gained practical
experience building an end-to-end computer vision
application.

I learned:

- How to train and use a YOLOv8 detection model.
- How to prepare datasets for computer vision.
- How to evaluate precision, recall, and mAP.
- How OpenCV processes images and video frames.
- How EasyOCR extracts text from detected plates.
- How to combine detection, preprocessing, and OCR.
- How to save predictions and visualize results.
- How to use Google Colab for AI development.
- How to organize project files and collaborate
  with team members using GitHub.

I also learned that detecting a license plate
successfully does not always mean its characters
can be recognized correctly.

## Challenges and Limitations

- Blurry and low-resolution license plates.
- Poor lighting and difficult camera angles.
- Incorrect or incomplete OCR predictions.
- Variations in license plate designs.
- Processing limitations with video footage.

Vehicle tracking and automatic best-frame selection
from the original blueprint were not included
in the final proof of concept.

## Project Files

- notebooks/ – Training and demonstration notebooks
- models/ – Trained YOLOv8 model
- demo_samples/ – Original images and video
- results/ – Detection outputs and performance metrics
- docs/ – Final presentation and documentation
- requirements.txt – Project dependencies

## Project Repository

https://github.com/malekoman14-ship-it/PlateVision-Final-Build

## Conclusion

PlateVision successfully demonstrates an AI-assisted
license plate detection and OCR workflow using
computer vision and deep learning.

The project achieved a reported detection mAP@50
of 96.8% and generated predictions from images
and video footage.

This final project helped me strengthen my skills
in model training, object detection, image processing,
OCR, model evaluation, and teamwork.

It also demonstrated how computer vision techniques
can be combined to address real-world problems.

## Team Members

- Oman Malek
- Camila Ferreira
- Rida Kashan
- Kim Nguyen
- Faizan
