
# Real-Time Facial Expression Recognition

A deep learning project for real-time facial expression recognition using Convolutional Neural Networks (CNN), TensorFlow, Keras, and OpenCV.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5275D9?style=flat-square&logo=opencv&logoColor=white)
![CNN](https://img.shields.io/badge/CNN-7454C6?style=flat-square)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-22314E?style=flat-square)
![Developed](https://img.shields.io/badge/Developed-2024-7454C6?style=flat-square)

## Project Overview

This project explores the application of deep learning and computer vision to facial expression recognition. It integrates a convolutional neural network with OpenCV to detect faces and classify facial expressions from a live camera feed.

## Project Objectives

- Explore convolutional neural networks for image classification.
- Apply image preprocessing techniques.
- Train a facial expression recognition model.
- Integrate deep learning with real-time face detection.
- Classify facial expressions into seven categories.
- Explore model performance and limitations.

## Technologies

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

## Limitations

This project is intended for educational purposes. Facial expression predictions represent visual expression categories and should not be interpreted as reliable measurements of a person's internal emotional state.

## References & Acknowledgments
This project draws on educational materials, tutorials, and existing implementations from the GitHub, Kaggle, and YouTube communities.


## Dataset

The model was trained using the Face Expression Recognition Dataset available on Kaggle.

- **Source:** [Face Expression Recognition Dataset](https://www.kaggle.com/datasets/jonathanoheix/face-expression-recognition-dataset)
- **Image Size:** 48 × 48 pixels
- **Color Mode:** Grayscale
- **Number of Classes:** 7

### Facial Expression Classes

- Angry
- Disgust
- Fear
- Happy
- Sad
- Surprise
- Neutral

## Data Preprocessing

- Convert images to grayscale.
- Resize images to 48 × 48 pixels.
- Normalize pixel values to the range [0, 1].
- Apply label encoding and one-hot encoding.
- Prepare training and validation datasets.

## CNN Architecture

The model uses a Sequential Convolutional Neural Network (CNN) for facial expression classification.

| Layer | Configuration |
|---|---|
| Input | 48 × 48 × 1 |
| Conv2D | 128 filters |
| Conv2D | 256 filters |
| Conv2D | 512 filters |
| Conv2D | 512 filters |
| Flatten | Feature vector |
| Dense | 512 units |
| Dense | 256 units |
| Output | 7 units (Softmax) |

MaxPooling and Dropout layers are used for dimensionality reduction and regularization.

## Training Configuration

| Parameter | Configuration |
|---|---|
| Optimizer | Adam |
| Loss Function | Categorical Cross-Entropy |
| Activation Function | ReLU |
| Output Activation | Softmax |
| Batch Size | 128 |
| Epochs | 100 |
| Evaluation Metric | Accuracy |

## Model Performance

| Metric | Accuracy |
|---|---:|
| Training Accuracy | 71.97% |
| Validation Accuracy | 63.36% |

The difference between training and validation accuracy suggests some overfitting and provides opportunities for further model improvement.



