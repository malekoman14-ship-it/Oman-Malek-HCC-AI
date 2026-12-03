# Module 2 – Image Processing: From Pixels to Perception

**Student Name:** Oman Malek  
**Course:** ITAI 1378 – Computer Vision and AI  
**Module:** 02

## Overview

This module focuses on the fundamentals of digital image processing and how computers represent images using numerical pixel values. It explores various image processing techniques and connects traditional mathematical operations with modern Artificial Intelligence applications.

## Learning Objectives

- Understand digital images, pixels, and RGB color channels.
- Learn grayscale conversion and image transformations.
- Apply brightness and contrast adjustments.
- Understand convolution, kernels, and image filtering.
- Explore edge detection and histogram equalization.
- Understand the relationship between traditional image processing and modern AI.

## Lab 02 – Image Processing

In this lab, I used Python and Google Colab to perform different image processing operations and understand how mathematical calculations affect digital images.

### Key Concepts

- RGB channel separation
- Grayscale conversion
- Pixel-level operations
- Brightness and contrast adjustment
- Gaussian blur
- Image sharpening
- Canny edge detection
- Histogram equalization
- Image scaling and rotation
- Perspective transformation

## Personal Experiments and Results

### Experiment 1 – Gaussian Blur

I tested different kernel sizes to understand their effects on image sharpness.

| Kernel Size | Sharpness Score |
|---|---:|
| Original Image | 403.89 |
| 3 × 3 | 54.61 |
| 7 × 7 | 10.47 |
| 15 × 15 | 2.08 |

**Observation:** Increasing the kernel size makes the image smoother but reduces sharpness and fine details.

### Experiment 2 – Canny Edge Detection

I experimented with different threshold values to understand their impact on edge detection.

| Threshold Values | Detected Edge Pixels |
|---|---:|
| 30, 80 | 668 |
| 50, 150 | 668 |
| 100, 200 | 668 |

**Observation:** All three threshold combinations produced the same results because the synthetic image contained simple and strong boundaries.

### Experiment 3 – Contrast Enhancement

I compared different contrast enhancement techniques.

| Method | Contrast Score |
|---|---:|
| Original Low-Contrast Image | 20.00 |
| Histogram Equalization | 87.87 |
| CLAHE | 21.37 |

**Observation:** Histogram equalization significantly increased contrast, while CLAHE provided a more controlled enhancement. Higher contrast does not necessarily mean better image quality.

## Journal 02 – Reflection

In my reflection journal, I discussed my understanding of digital image representation, mathematical operations, convolution, and image processing techniques.

I also explored how traditional image processing connects with modern AI image-generation tools such as Nano Banana.

The lab helped me understand the importance of selecting appropriate parameters and combining traditional image processing with AI models to achieve better results.

## Tools and Technologies

- Python
- Google Colab
- Jupyter Notebook
- OpenCV
- NumPy
- Matplotlib
- Pillow (PIL)

## Real-World Applications

- Autonomous vehicles
- Medical image analysis
- Facial recognition
- Security and surveillance
- Robotics
- Digital photography
- Object detection and image segmentation

## How to Run

1. Download or open the Lab 02 Jupyter Notebook.
2. Open the notebook in Google Colab.
3. Run the setup cell to install the required libraries.
4. Execute all code cells in sequential order.
5. Observe the processed images and experimental results.

## Module Files

| File | Description |
|---|---|
| L02_Malek_Oman_ITAI1378.ipynb | Image processing lab and personal experiments |
| J02_Oman_Malek_ITAI1378.docx | Reflection journal |
| README.md | Module documentation |

## What I Learned

Through this module, I learned that digital images are represented as numerical matrices and that mathematical operations can change their appearance and quality.

I gained practical experience with image filtering, edge detection, contrast enhancement, and geometric transformations. I also learned how different parameters influence image processing results and how these techniques can be used to prepare images for AI models.

## Conclusion

Module 2 provided a strong foundation in traditional image processing techniques. The knowledge and practical experience gained from this module will help me understand advanced computer vision concepts, including object detection, image segmentation, and deep learning.
