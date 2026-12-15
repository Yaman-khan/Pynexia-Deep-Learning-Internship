# Facial Emotion Recognition

## Pynexia Deep Learning Internship — Week 02, Task 04

### Project Overview

This project implements a Convolutional Neural Network (CNN) for facial expression classification using the FER2013 dataset and OpenCV-based face detection.

### Dataset

- Dataset: FER2013
- Number of classes: 7
- Testing images: 7,178
- Input image size: 48 × 48 pixels
- Image format: Grayscale

### Expression Categories

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad
- Surprise

### Technologies Used

- Python
- TensorFlow/Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

### Model Implementation

- Haar Cascade face detection
- Image resizing and preprocessing
- Convolutional Neural Network
- Categorical cross-entropy loss
- Softmax output activation
- Adam optimizer
- GPU-accelerated training

### Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 54% |
| Weighted Precision | 54% |
| Weighted Recall | 54% |
| Weighted F1-score | 52% |
| Macro F1-score | 43% |

### Class-wise Performance

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Angry | 42% | 37% | 40% |
| Disgust | 0% | 0% | 0% |
| Fear | 33% | 15% | 21% |
| Happy | 81% | 83% | 82% |
| Neutral | 46% | 63% | 53% |
| Sad | 35% | 50% | 41% |
| Surprise | 79% | 56% | 66% |

### Project Features

- Dataset exploration
- Image preprocessing
- CNN training and evaluation
- Training and validation graphs
- Confusion matrix
- Classification report
- Custom image prediction
- Face detection with bounding boxes
- Prediction confidence scores
- Trained model export

### Project Files

| File | Description |
|---|---|
| Facial_Emotion_Recognition.ipynb | Complete project implementation |
| Facial_Emotion_CNN.keras | Trained CNN model |
| README.md | Project documentation |

### How to Run

1. Open the notebook in Google Colab.
2. Enable T4 GPU acceleration.
3. Execute all cells sequentially.
4. Upload an example facial expression image.
5. View the predicted expression category and confidence score.

### Limitations

The model achieved approximately 54% test accuracy, with considerable variation across expression categories. In particular, the model failed to correctly classify Disgust examples in the test set.

Dataset imbalance, image quality and similarities between facial expressions may affect classification performance.

The model classifies visible facial expressions and cannot reliably determine a person's actual emotional state. It is intended for educational purposes.

### Conclusion

This project demonstrates the application of CNNs, image preprocessing, face detection and multi-class classification using the FER2013 dataset. Further improvements are needed to achieve more reliable classification across all categories.