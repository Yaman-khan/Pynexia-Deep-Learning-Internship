# Task 04 — Clothing Image Classification

## Project Overview

This project implements a Convolutional Neural Network (CNN) for classifying clothing images into ten categories using the Fashion-MNIST benchmark dataset.

## Dataset

- Dataset: Fashion-MNIST
- Total images: 70,000
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10

## Clothing Categories

T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag and Ankle boot.

## Technologies Used

- Python
- TensorFlow/Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Implementation

- Dataset exploration and visualization
- Image preprocessing and pixel normalization (0–1)
- CNN architecture development
- Convolutional and max-pooling layers
- Dense classification and softmax activation
- Model training and validation
- Performance evaluation
- Confusion matrix and classification report
- Individual clothing image prediction
- Prediction probability visualization
- Misclassification analysis
- Model saving and verification

## Training Configuration

- Optimizer: Adam
- Epochs: 10
- Batch size: 128
- Validation split: 10%
- Dropout: 0.3
- Loss function: Sparse categorical cross-entropy

## Evaluation Metrics

- Accuracy
- Loss
- Precision
- Recall
- F1-score
- Confusion matrix

## Project Files

- Clothing_Image_Classification.ipynb
- Clothing_Classification_CNN.keras
- README.md
## How to Run

Open Clothing_Image_Classification.ipynb in Google Colab and execute all cells sequentially. Change the image index in the individual prediction section to classify different clothing images from the Fashion-MNIST test dataset.

## Internship

Pynexia Deep Learning Internship — Week 01, Task 04.