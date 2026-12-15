# Traffic Sign Recognition

## Pynexia Deep Learning Internship — Week 02, Task 03

### Project Overview

This project implements a Convolutional Neural Network (CNN) for multi-class traffic sign recognition using the German Traffic Sign Recognition Benchmark (GTSRB) dataset.

### Dataset

- Dataset: GTSRB
- Number of classes: 43
- Testing images: 12,630
- Input image size: 48 × 48 pixels

### Technologies Used

- Python
- TensorFlow/Keras
- OpenCV
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

### Image Preprocessing

- Image resizing
- RGB color conversion
- CLAHE contrast normalization
- Pixel normalization

### Model Implementation

- Convolutional Neural Network
- Multi-class classification
- Softmax output activation
- Adam optimizer
- GPU-accelerated training

### Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 98% |
| Weighted Precision | 98% |
| Weighted Recall | 98% |
| Weighted F1-score | 98% |
| Macro Precision | 97% |
| Macro Recall | 95% |
| Macro F1-score | 96% |

### Project Features

- Traffic sign dataset exploration
- Image preprocessing and contrast enhancement
- CNN training and evaluation
- Training and validation performance graphs
- Confusion matrix
- Classification report
- Custom traffic sign image prediction
- Prediction confidence scores
- Trained model export

### Project Files

| File | Description |
|---|---|
| Traffic_Sign_Recognition.ipynb | Complete project implementation |
| Traffic_Sign_CNN.keras | Trained CNN model |
| README.md | Project documentation |

### How to Run

1. Open the notebook in Google Colab.
2. Enable T4 GPU acceleration.
3. Execute all cells sequentially.
4. Upload a traffic sign image for classification.
5. View the predicted category and confidence score.

### Limitations

Although the model achieved approximately 98% test accuracy, some categories demonstrated lower recall. An incorrect prediction was also observed during custom image testing. Performance may vary for images outside the training dataset.

This model is intended for educational purposes and is not validated for real-world driving or safety-critical applications.

### Conclusion

This project demonstrates the application of deep learning, contrast normalization and CNN-based multi-class classification for traffic sign recognition across 43 categories.