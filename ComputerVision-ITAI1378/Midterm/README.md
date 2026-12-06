
# Midterm Project – PlateVision
## AI-Powered License Plate Detection System

**Student Name:** Oman Malek  
**Course:** ITAI 1378 – Computer Vision and AI  
**Project:** Midterm Group Project  
**Project Tier:** Tier 2 – Advanced

## Project Overview

PlateVision is a computer vision project designed to
detect vehicle license plates from security-camera
footage using Artificial Intelligence.

The project was inspired by a real situation where a
security camera captured a suspicious vehicle, but
the license plate was difficult to identify.

Our goal was to design an AI-assisted system that
could detect vehicles, locate license plates, select
clear video frames, and help users review possible
license plate information.

## Problem Statement

Security cameras often record vehicles from different
angles, distances, and lighting conditions.

Motion blur, low resolution, and poor visibility can
make license plates difficult to read manually.

PlateVision aims to reduce manual video review by
automatically identifying potential license plate
evidence.

## Proposed Solution

Our proposed computer vision pipeline:

1. Upload security-camera footage.
2. Detect vehicles using YOLOv8.
3. Track vehicles using ByteTrack.
4. Detect license plates using a trained YOLO model.
5. Select the clearest available video frames.
6. Enhance images using OpenCV.
7. Extract possible plate characters using EasyOCR.
8. Present results for human verification.

The initial prototype focuses on detecting license
plates and displaying bounding boxes.

## Tools and Technologies

- Python
- Google Colab
- YOLOv8
- OpenCV
- ByteTrack
- EasyOCR
- PyTorch
- GitHub

## Dataset Information

**Primary Dataset:** UFPR-ALPR
- Approximately 4,500 annotated images
- Vehicle and license plate annotations

**Backup Dataset:** Kaggle License Plate Detection
- 10,125 images
- YOLO annotation format
- Training: 7,057 images
- Validation: 2,048 images
- Testing: 1,020 images

The datasets support training and evaluating license
plate detection models.

## Project Goals

- Detect license plates in images and videos.
- Reduce manual review of security footage.
- Identify usable license plate frames.
- Explore image enhancement and OCR.
- Evaluate model performance and limitations.

### Target Performance

- License plate detection: 0.70 mAP@50 or higher
- OCR accuracy: 70% or higher on readable plates
- Usable plate frames: 80% or higher

These are proposed performance targets rather
than verified final results.

## What I Learned

Through this midterm project, I learned how computer
vision can solve real-world security challenges.

I developed an understanding of:

- How YOLO detects vehicles and license plates.
- How object tracking follows vehicles across frames.
- How OpenCV processes and enhances video images.
- How OCR converts license plate images into text.
- How datasets are prepared for AI model training.
- The importance of model evaluation and accuracy.
- How to design an end-to-end computer vision pipeline.
- How to collaborate on an AI project using GitHub.

I also learned that license plate recognition can be
challenging because of image quality, lighting,
camera angles, and motion blur.

## Challenges and Limitations

- Low-resolution security footage
- Blurry or partially hidden license plates
- Inconsistent OCR predictions
- Dataset availability and quality
- Model accuracy under real-world conditions

The system is intended to assist human review rather
than guarantee vehicle identification.

## Project Repository

https://github.com/teachercamila1997-bit/PlateVision-Midterm-Blueprint

## Conclusion

PlateVision helped me understand how object detection,
vehicle tracking, image processing, and OCR can work
together in a computer vision application.

This midterm project provided valuable experience
in AI project planning, technical research,
dataset selection, and collaborative development.

It also established a foundation for building a more
complete license plate recognition system.

## Team Members

- Camila Ferreira da Silva
- Kim Nguyen
- Faizan Razzaq
- Rida Kashan
- Oman Malek
