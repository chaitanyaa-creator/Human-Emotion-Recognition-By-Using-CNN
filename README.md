
# Human Emotion Recognition Using CNN

## Overview

Human Emotion Recognition is a real-time computer vision project that detects facial expressions from a webcam feed and classifies emotions using a Convolutional Neural Network (CNN). The system combines OpenCV for face detection and TensorFlow/Keras for emotion classification.

The application captures live video, detects faces, extracts facial regions, and predicts the emotional state of a person in real time.

---

## Features

* Real-time facial emotion detection
* Face detection using Haar Cascade Classifier
* Emotion classification using CNN
* Live webcam integration
* Fast and efficient prediction
* Supports multiple emotions

---

## Emotion Categories

The model predicts the following emotions:

* Angry
* Disgust
* Fear
* Happy
* Neutral
* Sad
* Surprise

---

## Technologies Used

### Programming Language

* Python

### Libraries and Frameworks

* TensorFlow
* Keras
* OpenCV
* NumPy

### Machine Learning

* Convolutional Neural Network (CNN)

### Computer Vision

* Haar Cascade Face Detection

---

## Project Structure

```text
RealtimeEmotionDetection/
│
├── main.py
├── Emotion_Detection.py
├── model.h5
├── haarcascade_frontalface_default.xml
│
├── Models/
│   └── model_v_47.hdf5
│
├── Harcascade/
│   └── haarcascade_frontalface_default.xml
│
├── Image_Generator/
│   ├── Train_Image_Generator.ipynb
│   └── Validation_Image_Generator.ipynb
│
├── images/
│   └── train/
│
└── facial_emotion_recognition.ipynb
```

---

## Working Process

1. Capture video from webcam.
2. Convert frame to grayscale.
3. Detect faces using Haar Cascade.
4. Extract face region.
5. Resize image to 48 × 48 pixels.
6. Normalize pixel values.
7. Pass image to trained CNN model.
8. Predict emotion.
9. Display emotion label on the screen.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/chaitanyaa-creator/Human-Emotion-Recognition-By-Using-CNN.git
```

### Navigate to Project Folder

```bash
cd Human-Emotion-Recognition-By-Using-CNN
```

### Install Dependencies

```bash
pip install tensorflow
pip install opencv-python
pip install numpy
pip install pillow
```

---

## Run the Project

```bash
python main.py
```

A webcam window will open and start detecting emotions in real time.

Press **Q** to close the application.

---

## Model Information

The project uses a pre-trained CNN model stored in:

```text
model.h5
```

GitHub may not preview this file because of its size. However, the file can be downloaded and used locally without any issues.

---

## Applications

* Human Computer Interaction
* Smart Surveillance Systems
* Mental Health Monitoring
* Customer Sentiment Analysis
* E-learning Platforms
* Interactive AI Systems

---

## Future Enhancements

* Improve model accuracy using larger datasets
* Deploy as a web application using Streamlit
* Support multiple face tracking
* Add emotion statistics dashboard
* Deploy using cloud platforms

---

## Author

Chaitanya

Aspiring Data Analyst | Python Developer | Machine Learning Enthusiast

