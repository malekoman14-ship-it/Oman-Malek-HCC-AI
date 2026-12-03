# Module 4 – Traditional Neural Networks: Chihuahua or Muffin

**Student Name:** Oman Malek  
**Course:** ITAI 1378 – Computer Vision and AI  
**Module:** 04

## Overview

This module focuses on the fundamentals of neural networks and their applications in computer vision. The main objective is to build, train, and evaluate a traditional neural network that can distinguish between images of Chihuahuas and muffins.

This project demonstrates how neural networks learn from image data, recognize visual patterns, and perform binary image classification.

## Learning Objectives

- Understand the fundamental architecture of neural networks.
- Learn how to build neural networks using PyTorch.
- Understand image preprocessing and normalization.
- Learn how to convert images into tensors.
- Understand forward propagation and backpropagation.
- Explore loss functions and optimization algorithms.
- Evaluate model performance using training and validation accuracy.
- Understand the importance of hyperparameter tuning.

## Lab 04 – Chihuahua or Muffin Classification

In this lab, I built a traditional neural network using PyTorch to classify images into two categories:

- Chihuahua
- Muffin

The main challenge of this project is that Chihuahuas and muffins can have similar visual characteristics, making classification difficult.

## Dataset Information

The dataset was obtained from the Chihuahua vs. Muffin workshop repository.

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

**Dataset Source:**  
[Chihuahua vs. Muffin Workshop](https://github.com/patitimoner/workshop-chihuahua-vs-muffin)

## Data Preprocessing

Before training the neural network, the images were processed using the following techniques:

- Resizing images to 224 × 224 pixels.
- Converting images into PyTorch tensors.
- Normalizing RGB pixel values.
- Separating training and validation datasets.
- Loading images in batches using PyTorch DataLoader.
- Shuffling training data to improve the learning process.

## Neural Network Architecture

The project uses a traditional neural network called **MySkynet**, implemented using the PyTorch framework.

The neural network processes image pixel values and generates predictions for two output classes.

### Model Workflow

1. Input image
2. Image preprocessing
3. Conversion into tensors
4. Neural network processing
5. Classification prediction
6. Loss calculation
7. Backpropagation
8. Weight updates

## Model Configuration

| Parameter | Configuration |
|---|---|
| Model | MySkynet |
| Framework | PyTorch |
| Input Size | 224 × 224 × 3 |
| Output Classes | 2 |
| Batch Size | 32 |
| Learning Rate | 0.1 |
| Number of Epochs | 3 |
| Optimizer | Stochastic Gradient Descent (SGD) |
| Loss Function | CrossEntropyLoss |
| Processing Device | GPU or CPU |

## Model Training and Results

The neural network was trained for three epochs. Training and validation performance were monitored after each epoch.

| Epoch | Training Loss | Training Accuracy | Validation Loss | Validation Accuracy |
|---|---:|---:|---:|---:|
| 1 | 0.6803 | 61.67% | 0.6478 | 80.00% |
| 2 | 0.6258 | 77.50% | 0.6088 | 83.33% |
| 3 | 0.5676 | 86.67% | 0.5447 | 86.67% |

### Final Results

- **Training Accuracy:** 86.67%
- **Validation Accuracy:** 86.67%
- **Training Loss:** 0.5676
- **Validation Loss:** 0.5447
- **Correct Validation Predictions:** 26 out of 30
- **Incorrect Validation Predictions:** 4 out of 30

## Performance Analysis

The results demonstrate that the neural network improved its performance with each training epoch.

Training accuracy increased from 61.67% to 86.67%, while validation accuracy increased from 80% to 86.67%.

Both training and validation loss decreased throughout the training process, indicating that the model was learning useful patterns from the dataset.

The final training and validation accuracies were equal, showing no obvious accuracy gap in this particular run. However, additional testing with a larger dataset would be necessary to evaluate generalization more reliably.

## Key Concepts

### Forward Propagation

Forward propagation is the process of passing input data through the neural network to generate predictions.

### Backpropagation

Backpropagation calculates gradients based on prediction errors so that the optimizer can update the model's weights.

### Loss Function

CrossEntropyLoss measures the difference between the model's predictions and the actual class labels.

### Optimizer

Stochastic Gradient Descent (SGD) updates the neural network's weights to reduce prediction errors.

### Epochs

An epoch represents one complete pass through the training dataset.

### Learning Rate

The learning rate controls how much the model's weights are adjusted during training.

## Tools and Technologies

- Python
- Google Colab
- Jupyter Notebook
- PyTorch
- Torchvision
- Matplotlib
- Pillow (PIL)
- Tqdm
- GitHub

## Real-World Applications

- Image classification
- Animal recognition
- Food recognition
- Medical image analysis
- Automated product inspection
- Robotics
- Computer vision-based automation

## How to Run

1. Download the Lab 04 Jupyter Notebook.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Clone the Chihuahua vs. Muffin workshop repository using the provided code.
4. Import the required Python libraries.
5. Load and preprocess the image dataset.
6. Initialize the neural network.
7. Configure the loss function and optimizer.
8. Train the model.
9. Evaluate the validation accuracy and visualize predictions.

## Module Files

| File | Description |
|---|---|
| L04_Oman_Malek_ITAI_1378(1).ipynb | Neural network implementation, training, evaluation, and visualization |
| README.md | Module documentation |

## What I Learned

Through this module, I learned how traditional neural networks process images and perform classification tasks.

I gained practical experience with PyTorch, image preprocessing, tensors, data loaders, loss functions, and optimization algorithms.

I also learned how forward propagation and backpropagation work
