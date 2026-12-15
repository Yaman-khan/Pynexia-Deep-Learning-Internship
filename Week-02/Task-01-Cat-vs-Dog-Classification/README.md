# Cat vs Dog Classification

## Pynexia Deep Learning Internship — Week 02, Task 01

### Project Overview

This project implements a Convolutional Neural Network (CNN) for binary image classification of cats and dogs.

### Dataset

- Dataset: TensorFlow Cats vs Dogs
- Total images: 23,262
- Training images: 16,283
- Validation images: 3,490
- Testing images: 3,489
- Number of classes: 2

### Technologies Used

- Python
- TensorFlow/Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

### Image Preprocessing

- Image resizing to 128 × 128 pixels
- Pixel normalization between 0 and 1
- Dataset shuffling and batching

### Data Augmentation

- Random rotation
- Random zoom
- Random shear
- Horizontal flipping

### CNN Architecture

- Three convolutional layers
- Max pooling layers
- Global average pooling
- Dense layer
- Dropout
- Sigmoid output activation

### Training Configuration

- Optimizer: Adam
- Loss function: Binary cross-entropy
- Maximum epochs: 10
- Batch size: 32
- Learning rate: 0.001
- Early stopping
- Learning rate reduction

### Model Performance

The trained CNN achieved a test accuracy of 76.55% on 3,489 unseen images.

| Metric | Result |
|---|---:|
| Test Accuracy | 76.55% |
| Weighted Precision | 76.70% |
| Weighted Recall | 76.55% |
| Weighted F1-score | 76.54% |

### Class-wise Performance

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Cat | 74.51% | 79.71% | 77.02% |
| Dog | 78.84% | 73.49% | 76.07% |

### Project Features

- Dataset exploration and visualization
- Training and validation performance graphs
- Confusion matrix
- Classification report
- Custom image prediction with confidence scores
- Trained model export

### Project Files

| File | Description |
|---|---|
| Cat_vs_Dog_Classification.ipynb | Complete implementation |
| Cat_vs_Dog_CNN.keras | Trained inference model |
| README.md | Project documentation |

### Model Export

Training-only augmentation layers were excluded from the exported model to resolve a Keras RandomShear serialization issue while preserving the trained classification layers and weights.

### How to Run

1. Open the notebook in Google Colab.
2. Enable T4 GPU acceleration.
3. Run all cells sequentially.
4. Upload a cat or dog image for prediction.

### Conclusion

This project demonstrates the practical application of CNNs, image preprocessing and data augmentation for binary image classification, achieving a test accuracy of 76.55%.