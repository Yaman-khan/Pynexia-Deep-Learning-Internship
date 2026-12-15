# Real-Time Face Mask Detection

## Pynexia Deep Learning Internship — Week 02, Task 02

### Project Overview

This project implements a real-time face mask detection system using a Convolutional Neural Network (CNN) and OpenCV. The system detects faces through a live webcam feed and classifies them as MASK or NO MASK with confidence scores.

### Technologies Used

- Python
- TensorFlow/Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- JavaScript for webcam integration

### Image Preprocessing

- Image resizing to 96 × 96 pixels
- RGB color conversion
- Pixel normalization
- Dataset splitting

### Model Performance

The trained CNN achieved approximately 88% accuracy on 614 test images.

| Metric | Result |
|---|---:|
| Test Accuracy | 88% |
| Weighted Precision | 88% |
| Weighted Recall | 88% |
| Weighted F1-score | 88% |

### Class-wise Performance

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| MASK | 90% | 87% | 89% | 325 |
| NO MASK | 86% | 89% | 88% | 289 |

### Real-Time Detection

- Haar Cascade face detection
- Live webcam integration
- CNN-based mask classification
- Green bounding box for MASK predictions
- Red bounding box for NO MASK predictions
- Prediction confidence scores
- Camera stopping functionality

### Project Files

| File | Description |
|---|---|
| Real_Time_Face_Mask_Detection.ipynb | Complete project implementation |
| Face_Mask_CNN.keras | Trained CNN model |
| README.md | Project documentation |

### How to Run

1. Open the notebook in Google Colab.
2. Enable T4 GPU acceleration.
3. Execute the notebook cells sequentially.
4. Allow webcam access when requested.
5. Observe live face mask predictions.
6. Click Stop Camera after testing.

### Limitations

Real-time classification performance may vary depending on lighting, camera quality, face orientation and differences between training and webcam images. An incorrect low-confidence prediction was observed during webcam testing.

### Conclusion

This project demonstrates the integration of deep learning, computer vision and real-time webcam processing for face mask detection. The CNN achieved approximately 88% test accuracy, and live face detection and prediction display were successfully implemented.