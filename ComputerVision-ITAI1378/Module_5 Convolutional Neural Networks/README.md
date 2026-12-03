# Module 5 – Convolutional Neural Networks (CNN)

**Student Name:** Oman Malek
**Course:** ITAI 1378 – Computer Vision and AI
**Module:** 05

## Overview

This module focuses on Convolutional Neural Networks (CNNs)
for image classification. The objective is to build, train,
and evaluate a CNN that distinguishes between Chihuahua
and muffin images using PyTorch.

## Learning Objectives

- Understand CNN architecture and convolutional layers.
- Apply image preprocessing and data augmentation.
- Train and evaluate an image classification model.
- Experiment with epochs, learning rates, and layers.
- Compare CNNs with traditional neural networks.

## Lab 05 – Chihuahua or Muffin

The CNN automatically extracts visual features such as
edges, textures, shapes, and patterns to classify images
into two categories: Chihuahua and Muffin.

## Dataset and Model Configuration

| Parameter | Details |
|---|---|
| Total Images | 150 |
| Training Images | 120 |
| Validation Images | 30 |
| Image Size | 224 × 224 |
| Classes | 2 |
| Convolutional Layers | 3 |
| Batch Size | 32 |
| Epochs | 10 |
| Learning Rate | 0.001 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Dropout | 0.5 |

## Model Results

| Metric | Result |
|---|---:|
| Final Training Accuracy | 97.50% |
| Final Validation Accuracy | 93.33% |
| Best Validation Accuracy | 100% |
| Training Loss | 0.0933 |
| Validation Loss | 0.1496 |
| Correct Predictions | 28/30 |

## Personal Experiments

| Experiment | Final Validation Accuracy |
|---|---:|
| 5 Epochs | 86.67% |
| 10 Epochs | 96.67% |
| 15 Epochs | 96.67% |
| Learning Rate 0.001 | 96.67% |
| Learning Rate 0.0001 | 86.67% |
| 3 Convolutional Blocks | 96.67% |
| 2 Convolutional Blocks | 76.67% |

These experiments showed how changing hyperparameters
and network architecture affects model performance.
The experiment results represent separate training runs.

## Comparison with Module 4

| Model | Final Validation Accuracy |
|---|---:|
| Traditional Neural Network | 86.67% |
| Convolutional Neural Network | 93.33% |

The CNN achieved higher validation accuracy, although
the training configurations were also different.

## Tools and Technologies

- Python
- Google Colab
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

1. Open the notebook in Google Colab.
2. Enable GPU acceleration if available.
3. Run all code cells in sequential order.
4. Train the model and evaluate the results.

## Module Files

- Lab05_CNN_Chihuahua_Muffin.ipynb
- README.md

## What I Learned

I learned how CNNs extract visual features using
convolutional and pooling layers. I also gained practical
experience with data augmentation, dropout, model training,
and hyperparameter tuning.

The experiments helped me understand that higher training
accuracy does not always guarantee better performance
on unseen images.

## Future Improvements

- Use a larger dataset.
- Implement transfer learning.
- Apply early stopping.
- Save the best-performing model.
- Evaluate using an independent test dataset.

## Conclusion

Module 5 provided practical experience in building and
evaluating CNNs. The model achieved a final validation
accuracy of 93.33%, demonstrating the effectiveness of
CNNs for image classification.
