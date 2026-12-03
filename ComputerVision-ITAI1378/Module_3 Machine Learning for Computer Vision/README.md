# Module 3 – Computer Vision with Classical Machine Learning

**Student Name:** Oman Malek  
**Course:** ITAI 1378 – Computer Vision and AI  
**Module:** 03

## Overview

This module focuses on applying classical machine learning techniques to computer vision. It explores how machines recognize faces by extracting meaningful features from images and using machine learning algorithms for classification.

The module also emphasizes data preparation, model training, overfitting, cross-validation, and model evaluation.

## Learning Objectives

- Understand the classical machine learning pipeline for computer vision.
- Learn data preparation and dataset splitting.
- Understand image feature extraction techniques.
- Implement Support Vector Machine (SVM) and Random Forest algorithms.
- Identify and understand overfitting.
- Compare model performance using accuracy metrics.
- Understand the importance of model generalization.

## Lab 03 – Computer Vision with Classical Machine Learning

In this lab, I developed a facial recognition system using classical machine learning algorithms. I extracted features from facial images, trained multiple models, and compared their performance to select the best model.

## Dataset Information

The lab uses the Olivetti Faces Dataset, available through Scikit-learn.

| Parameter | Details |
|---|---|
| Dataset | Olivetti Faces |
| Total Images | 400 |
| Number of People | 40 |
| Images per Person | 10 |
| Image Dimensions | 64 × 64 |
| Pixels per Image | 4,096 |
| Image Type | Grayscale |

### Dataset Splitting

| Dataset | Images | Percentage |
|---|---:|---:|
| Training | 240 | 60% |
| Validation | 80 | 20% |
| Testing | 80 | 20% |
| Total | 400 | 100% |

## Feature Extraction Techniques

### 1. Histogram of Oriented Gradients (HOG)

HOG extracts important information about image edges, shapes, and gradient directions. It helps identify facial structures such as the eyes, nose, mouth, and face outline.

HOG reduced the original 4,096 pixel values to 1,764 features.

### 2. Local Binary Pattern (LBP)

LBP extracts texture information by comparing neighboring pixel values. It helps identify local patterns and surface details within an image.

## Machine Learning Algorithms

### Support Vector Machine (SVM)

SVM is a classification algorithm that finds suitable decision boundaries between different classes. In this lab, it was used to distinguish between different individuals based on extracted facial features.

### Random Forest

Random Forest is a machine learning algorithm that combines multiple decision trees to make predictions. It was used to compare classification performance and demonstrate overfitting.

## Model Performance and Results

| Model | Training Accuracy | Validation Accuracy | Overfitting Gap |
|---|---:|---:|---:|
| SVM + HOG | 100% | 96.3% | 3.7% |
| SVM + LBP | 57.1% | 41.2% | 15.8% |
| Random Forest + HOG | 100% | 88.7% | 11.3% |
| Random Forest + LBP | 100% | 38.8% | 61.3% |

### Best Performing Model

**SVM + HOG**

- Training Accuracy: 100%
- Validation Accuracy: 96.3%
- Overfitting Gap: 3.7%

SVM with HOG features was selected because it achieved the highest validation accuracy and the smallest overfitting gap among the four compared models.

## Overfitting Experiment

I compared two Random Forest models with different levels of complexity to understand how model parameters affect performance.

| Model | Training Accuracy | Validation Accuracy | Overfitting Gap |
|---|---:|---:|---:|
| Complex Random Forest | 100% | 92.5% | 7.5% |
| Restricted Random Forest | 100% | 75% | 25% |

### Observation

Although the restricted model was designed to reduce overfitting, the complex model performed better on the validation dataset in this experiment.

This demonstrated that reducing model complexity does not always improve performance. Models should be evaluated using actual results rather than assumptions.

## Cross-Validation

I performed five-fold stratified cross-validation on the restricted Random Forest model to understand its performance across different data splits.

- Number of Folds: 5
- Mean Cross-Validation Accuracy: 77.9%
- Standard Deviation: 7.5%

Cross-validation helps provide a more reliable estimate of model performance than relying on a single data split.

## Tools and Technologies

- Python
- Jupyter Notebook
- NumPy
- OpenCV
- Scikit-learn
- Scikit-image
- Matplotlib
- Seaborn

## Real-World Applications

- Facial recognition systems
- Biometric authentication
- Security and surveillance
- Image classification
- Object recognition
- Access control systems
- Computer vision-based robotics

## How to Run

1. Download the Lab 03 Jupyter Notebook.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries if necessary.
4. Run all code cells in sequential order.
5. Load and explore the Olivetti Faces Dataset.
6. Extract HOG and LBP features.
7. Train the SVM and Random Forest models.
8. Analyze the accuracy, visualizations, and model performance.

## Module Files

| File | Description |
|---|---|
| L03_A_OmanMalek_ITAI_1378-2.ipynb | Classical machine learning lab, experiments, and reflection questions |
| README.md | Module documentation |

## What I Learned

Through this module, I learned how classical machine learning algorithms can recognize and classify images using meaningful features instead of raw pixel values.

I gained practical experience with feature extraction, data preparation, model training, and performance evaluation. I also learned that achieving high training accuracy does not necessarily mean that a model will perform well on unseen data.

Additionally, I understood the importance of cross-validation, proper dataset splitting, and selecting models based on their ability to generalize.

## Future Improvements

- Collect more facial images for training.
- Apply data augmentation techniques.
- Perform hyperparameter tuning.
- Explore Principal Component Analysis (PCA).
- Compare classical machine learning with deep learning models.
- Evaluate the selected model on the untouched test dataset.

## Conclusion

Module 3 provided practical experience in building computer vision systems using classical machine learning. The experimental results demonstrated that selecting appropriate features and machine learning algorithms is important for achieving reliable performance.

SVM combined with HOG features achieved the best validation accuracy of 96.3%. The knowledge gained from this module provides a strong foundation for advanced computer vision techniques, neural networks, and deep learning.
