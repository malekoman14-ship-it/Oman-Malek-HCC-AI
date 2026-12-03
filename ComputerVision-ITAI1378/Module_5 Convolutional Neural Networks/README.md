# Module 5 – Convolutional Neural Networks (CNN): Chihuahua or Muffin

**Student Name:** Oman Malek  
**Course:** ITAI 1378 – Computer Vision and AI  
**Module:** 05

## Overview

This module focuses on Convolutional Neural Networks (CNNs) and their applications in computer vision. The main objective is to build, train, and evaluate a CNN that can distinguish between images of Chihuahuas and muffins.

This module also explores how CNNs improve image classification by automatically extracting spatial features such as edges, textures, shapes, and patterns.

## Learning Objectives

- Understand the architecture and functionality of CNNs.
- Learn how convolutional and pooling layers work.
- Implement a CNN using PyTorch.
- Apply image preprocessing and data augmentation.
- Understand activation functions and dropout.
- Train and evaluate a deep learning model.
- Experiment with epochs, learning rates, and model architecture.
- Compare CNN performance with traditional neural networks.

## Lab 05 – Chihuahua or Muffin Classification

In this lab, I developed a Convolutional Neural Network to classify images into two categories:

- Chihuahua
- Muffin

Unlike the traditional neural network developed in Module 4, this CNN uses convolutional layers to extract meaningful visual features while preserving the spatial relationships between pixels.

## Dataset Information

| Parameter | Details |
|---|---|
| Total Images | 150 |
| Training Images | 120 |
| Validation Images | 30 |
| Number of Classes | 2 |
| Image Dimensions | 224 × 224 |
| Color Channels | RGB |
| Training Split | 80% |
| Validation Split | 20% |

## Data Preprocessing and Augmentation

The following techniques were applied to prepare the images for training:

- Resizing images to 224 × 224 pixels.
- Random horizontal flipping of training images.
- Random rotation of up to 10 degrees.
- Converting images into PyTorch tensors.
- Normalizing images using ImageNet mean and standard deviation.
- Loading images in batches using PyTorch DataLoader.
- Shuffling training images.

Data augmentation helps increase the variety of training images and can improve the model's ability to generalize.

## CNN Architecture

The model is named **ChihuahuaMuffinCNN** and consists of three convolutional blocks followed by fully connected layers.

| Layer | Configuration |
|---|---|
| Input | 224 × 224 × 3 |
| Convolutional Layer 1 | 32 filters |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Convolutional Layer 2 | 64 filters |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Convolutional Layer 3 | 128 filters |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Flatten | 100,352 features |
| Fully Connected Layer | 512 neurons |
| Dropout | 50% |
| Output Layer | 2 classes |

**Total Trainable Parameters:** 51,475,010

## Model Configuration

| Parameter | Configuration |
|---|---|
| Framework | PyTorch |
| Model | ChihuahuaMuffinCNN |
| Batch Size | 32 |
| Learning Rate | 0.001 |
| Epochs | 10 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Activation Function | ReLU |
| Dropout Rate | 0.5 |

## Model Training and Results

The CNN was trained for 10 epochs, and its training and validation performance were recorded.

| Epoch | Training Loss | Training Accuracy | Validation Loss | Validation Accuracy |
|---|---:|---:|---:|---:|
| 1 | 3.7373 | 47.50% | 0.5903 | 73.33% |
| 2 | 0.6834 | 55.83% | 0.5558 | 66.67% |
| 3 | 0.5289 | 72.50% | 0.5156 | 70.00% |
| 4 | 0.4378 | 80.83% | 0.2820 | 93.33% |
| 5 | 0.3304 | 89.17% | 0.2721 | 86.67% |
| 6 | 0.2866 | 88.33% | 0.2340 | 93.33% |
| 7 | 0.2366 | 90.83% | 0.1924 | 93.33% |
| 8 | 0.2010 | 92.50% | 0.1248 | 100% |
| 9 | 0.1469 | 95.00% | 0.0905 | 100% |
| 10 | 0.0933 | 97.50% | 0.1496 | 93.33% |

### Final Results

- **Final Training Accuracy:** 97.50%
- **Final Validation Accuracy:** 93.33%
- **Highest Validation Accuracy:** 100%
- **Final Training Loss:** 0.0933
- **Final Validation Loss:** 0.1496
- **Correct Validation Predictions:** 28 out of 30
- **Incorrect Validation Predictions:** 2 out of 30

## Personal Experiments and Analysis

### Experiment 1 – Changing the Number of Epochs

I experimented with different numbers of training epochs to understand their impact on model performance.

| Number of Epochs | Final Validation Accuracy |
|---|---:|
| 5 | 86.67% |
| 10 | 96.67% |
| 15 | 96.67% |

**Observation:** Increasing the number of epochs from 5 to 10 improved validation accuracy. However, increasing it to 15 did not provide further improvement in validation accuracy.

### Experiment 2 – Changing the Learning Rate

I tested different learning rates to understand how they affect the model's learning process.

| Learning Rate | Epochs | Final Validation Accuracy |
|---|---:|---:|
| 0.001 | 10 | 96.67% |
| 0.0001 | 10 | 86.67% |

**Observation:** The learning rate of 0.001 produced better final validation accuracy in this experiment. The lower learning rate also reached 96.67% during earlier epochs, demonstrating the importance of monitoring model performance throughout training.

### Experiment 3 – Changing the CNN Architecture

I compared the original CNN architecture with a smaller CNN containing two convolutional blocks and adaptive pooling.

| Architecture | Final Validation Accuracy |
|---|---:|
| Original CNN – 3 Convolutional Blocks | 96.67% |
| Smaller CNN – 2 Convolutional Blocks | 76.67% |

**Observation:** The original CNN achieved better final validation accuracy. However, the
