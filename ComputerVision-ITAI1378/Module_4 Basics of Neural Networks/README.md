# Module 4 – Traditional Neural Networks

**Student Name:** Oman Malek
**Course:** ITAI 1378 – Computer Vision and AI
**Module:** 04

## Overview

This module focuses on traditional neural networks
and their applications in computer vision. The objective
is to build, train, and evaluate a neural network that
classifies images of Chihuahuas and muffins using PyTorch.

## Learning Objectives

- Understand traditional neural network architecture.
- Learn image preprocessing and normalization.
- Understand forward propagation and backpropagation.
- Explore loss functions and optimization algorithms.
- Train and evaluate an image classification model.

## Lab 04 – Chihuahua or Muffin

In this lab, I developed a traditional neural network
called MySkynet to classify images into two categories:
Chihuahua and Muffin.

The model learns visual patterns from image pixel values
and uses them to generate classification predictions.

## Dataset and Model Configuration

| Parameter | Details |
|---|---|
| Total Images | 150 |
| Training Images | 120 |
| Validation Images | 30 |
| Image Size | 224 × 224 |
| Classes | 2 |
| Model | MySkynet |
| Batch Size | 32 |
| Epochs | 3 |
| Learning Rate | 0.1 |
| Optimizer | SGD |
| Loss Function | CrossEntropyLoss |

## Model Training Results

| Epoch | Training Accuracy | Validation Accuracy |
|---|---:|---:|
| 1 | 61.67% | 80.00% |
| 2 | 77.50% | 83.33% |
| 3 | 86.67% | 86.67% |

## Final Results

| Metric | Result |
|---|---:|
| Training Accuracy | 86.67% |
| Validation Accuracy | 86.67% |
| Training Loss | 0.5676 |
| Validation Loss | 0.5447 |
| Correct Predictions | 26/30 |
| Incorrect Predictions | 4/30 |

## Performance Analysis

The model improved its accuracy with each training epoch.
Both training and validation losses decreased, indicating
that the neural network was learning useful patterns.

Additional testing with a larger dataset would help
evaluate the model's generalization.

## Key Concepts

- Image preprocessing
- Tensors and DataLoaders
- Forward propagation
- Backpropagation
- Loss functions
- Gradient descent
- Learning rate and epochs
- Binary image classification

## Tools and Technologies

- Python
- Google Colab
- Jupyter Notebook
- PyTorch
- Torchvision
- Matplotlib
- Pillow (PIL)

## How to Run

1. Open the notebook in Google Colab.
2. Download the dataset using the provided code.
3. Run all code cells in sequential order.
4. Train the neural network.
5. Evaluate the accuracy and visualize predictions.

## Module Files

- L04_Oman_Malek_ITAI_1378(1).ipynb
- README.md

## What I Learned

I learned how traditional neural networks process images
and perform classification tasks. I gained practical
experience with PyTorch, image preprocessing, model
training, loss functions, and optimization algorithms.

I also learned how forward propagation and backpropagation
work together to improve model predictions.

## Future Improvements

- Increase the number of training epochs.
- Experiment with different learning rates.
- Compare SGD and Adam optimizers.
- Modify the neural network architecture.
- Use a larger dataset.
- Compare traditional neural networks with CNNs.

## Conclusion

Module 4 provided practical experience in building and
training traditional neural networks. The model achieved
a validation accuracy of 86.67% after three epochs.

This module provides a foundation for understanding
Convolutional Neural Networks and deep learning.
