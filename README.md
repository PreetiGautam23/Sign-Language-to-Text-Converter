# Sign Language to Text Converter

A real-time Sign Language Recognition System using Computer Vision, Hand Gesture Detection, and Convolutional Neural Networks (CNN).

The project aims to bridge communication gaps by recognizing hand gestures through a webcam and converting them into readable text. It uses image processing techniques and a pre-trained CNN model to classify hand gestures.

---

## Abstract

Sign language is an important means of communication for people with hearing and speech impairments. However, communication can become difficult when the other person does not understand sign language.

This project presents a computer vision-based approach to recognizing hand gestures and translating them into text. The system captures hand movements through a webcam, processes the input using hand detection and image processing techniques, and uses a trained Convolutional Neural Network (CNN) model to recognize gestures.

The recognized gestures are converted into corresponding characters or text. The project also includes speech-related functionality using a text-to-speech library.

The objective is to explore how computer vision and deep learning can be used to develop accessible and interactive communication systems.

---

## 1. Introduction

Sign language uses hand gestures, facial expressions, and body movements to communicate information. Among different sign languages, American Sign Language (ASL) uses specific hand configurations to represent alphabets, words, and expressions.

Manual communication can create challenges when people unfamiliar with sign language interact with individuals who rely on it.

This project focuses on fingerspelling-based hand gesture recognition. It uses a webcam as the input device and computer vision techniques to identify hand gestures.

The system processes the captured hand image and predicts the corresponding character using a pre-trained CNN model. By combining recognized characters, the system can help form text from hand gestures.

## 2. Objectives

The major objectives of this project are:

- To recognize hand gestures using a webcam.
- To detect and track hand movements through computer vision.
- To process hand images for gesture classification.
- To use a pre-trained CNN model for recognizing hand gesture patterns.
- To convert recognized gestures into readable text.
- To explore text-to-speech functionality for audio output.
- To understand the practical application of deep learning in assistive technology.

## 3. Scope and Motivation

The project explores a vision-based sign language recognition approach that does not require specialized gloves or additional wearable hardware.

A standard webcam is used to capture hand gestures, making the system relatively accessible and easy to experiment with.

Potential applications include:

- Assistive communication systems.
- Human-computer interaction.
- Educational tools for learning sign language.
- Computer vision-based gesture recognition.
- Further development of accessible communication technologies.

**Note:** This implementation focuses on gesture-based alphabet recognition and should not be considered a complete natural sign language translation system.

---

## 4. System Architecture and Workflow

The system follows a sequence of image acquisition, hand detection, image processing, gesture classification, and output generation.

### Working Workflow

1. **Image Acquisition:** The webcam captures the user's hand gestures.
2. **Hand Detection:** The hand is detected from the captured frame using the hand-tracking functionality.
3. **Image Processing:** The detected hand region is processed to prepare it for classification.
4. **Feature Representation:** The hand gesture is represented in a form suitable for the trained model.
5. **Gesture Classification:** The pre-trained CNN model predicts the gesture class.
6. **Text Generation:** The predicted gesture is mapped to its corresponding character.
7. **Output:** Recognized characters are displayed as text, with speech functionality included in the implementation.

### System Flow

```text
       Webcam Input
            |
            v
       Hand Detection
            |
            v
      Image Processing
            |
            v
    Gesture Representation
            |
            v
      Trained CNN Model
            |
            v
     Gesture Classification
            |
            v
      Character Mapping
            |
            v
       Text Generation
            |
            v
      Text / Speech Output
```

---

## 5. Data Acquisition and Image Processing

Image acquisition is the first stage of a vision-based gesture recognition system.

The webcam captures images containing hand gestures. These images are processed to identify the hand and extract useful visual information.

### Hand Detection

The implementation uses the HandDetector functionality provided by the `cvzone` hand-tracking module.

Hand detection helps identify the hand region in the camera frame and provides information required for subsequent processing.

### Image Processing

The captured image is processed using OpenCV.

Image processing helps prepare the input for gesture recognition by working with the detected hand region and the required image representation.

The project also includes a white background image (`white.jpg`) used by the prediction implementation.

---

## 6. Gesture Classification Using CNN

A Convolutional Neural Network (CNN) is a deep learning architecture commonly used for image classification and computer vision applications.

CNNs automatically learn visual patterns from images through multiple layers.

### Main CNN Components

**1. Convolutional Layer**

Extracts visual features such as edges, shapes, and patterns using learnable filters.

**2. Activation Function**

Introduces non-linearity into the network, allowing it to learn complex patterns.

**3. Pooling Layer**

Reduces the spatial dimensions of feature maps and helps decrease computational requirements.

**4. Flatten Layer**

Converts multidimensional feature maps into a one-dimensional representation.

**5. Fully Connected Layer**

Uses the extracted features to perform classification.

**6. Output Layer**

Produces class scores used to determine the predicted gesture.

### Model Used

The repository contains a pre-trained CNN model:

`cnn8grps_rad1_model.h5`

The model is loaded using Keras and used by the prediction script to classify hand gestures.

The model filename indicates an eight-group classification approach. The implementation uses the trained model rather than training a new model during normal prediction execution.

---

## 7. Text and Speech Output

After gesture classification, the predicted class is processed to obtain the corresponding character.

Recognized characters can be combined to form text.

The project also includes text-to-speech functionality using the `pyttsx3` Python library, which provides speech synthesis.

This allows the implementation to explore both visual text output and audio-based communication.

---

## 8. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing and webcam input |
| TensorFlow / Keras | Loading and using the trained CNN model |
| NumPy | Numerical operations |
| cvzone | Hand detection and tracking |
| Tkinter | Graphical user interface |
| Pillow | Image handling |
| PyEnchant | Dictionary-based word support |
| pyttsx3 | Text-to-speech functionality |

---

## 9. Hardware and Software Requirements

### Hardware Requirements

- Laptop or desktop computer.
- Webcam.
- Minimum 4 GB RAM recommended.

### Software Requirements

- Windows operating system.
- Python 3.10.
- Visual Studio Code or PyCharm.
- Required Python libraries.

---

## 10. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/PreetiGautam23/Sign-Language-to-Text-Converter.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Sign-Language-to-Text-Converter
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install numpy opencv-python tensorflow keras cvzone pillow pyttsx3 pyenchant
```

Depending on your Windows setup, PyEnchant may also require the underlying Enchant library.

### Step 5: Run the Project

For the main prediction implementation:

```bash
python final_pred.py
```

Make sure that:
- Your webcam is connected and accessible.
- The trained model file is present in the project directory.
- The required Python dependencies are installed.

---

## 11. Project Structure

```text
Sign-Language-to-Text-Converter/
│
├── camera_test.py
│
├── data_collection_binary.py
├── data_collection_final.py
│
├── final_pred.py
├── prediction_wo_gui.py
│
├── cnn8grps_rad1_model.h5
├── white.jpg
│
├── README.md
└── .gitignore
```

### File Description

| File | Description |
|---|---|
| `camera_test.py` | Webcam testing |
| `data_collection_binary.py` | Binary image data collection |
| `data_collection_final.py` | Additional gesture data collection |
| `final_pred.py` | Main gesture prediction implementation |
| `prediction_wo_gui.py` | Prediction implementation without the GUI |
| `cnn8grps_rad1_model.h5` | Pre-trained CNN model |
| `white.jpg` | White background image used in prediction |

---

## 12. Limitations and Future Enhancements

### Current Limitations

- Recognition performance can depend on camera quality and hand visibility.
- Hand positioning and movement may affect classification.
- The implementation focuses on gesture-based recognition rather than complete sentence-level sign language translation.
- The current model is pre-trained and its performance has not been independently benchmarked in this repository.

### Future Enhancements

- Support for a larger vocabulary of sign language gestures.
- Improved recognition under different lighting and background conditions.
- Better handling of continuous hand movements.
- Real-time sentence formation and improved text processing.
- Integration with a web-based interface.
- Support for additional sign languages.

---

## 13. Learning Outcomes

Working with this project provides exposure to:

- Computer vision and image processing.
- Real-time webcam integration using OpenCV.
- Hand detection and gesture recognition.
- CNN-based image classification.
- Loading and using pre-trained deep learning models.
- Python application development.
- Text-to-speech integration.

---

## 14. Acknowledgement

This repository is an adaptation and learning-oriented organization of an existing Sign Language to Text and Speech Conversion project.

Credit for the original implementation, model, and associated work belongs to the respective original contributors.

Original project source: [Sign Language to Text and Speech Conversion](https://github.com/Devansh-47/Sign-Language-To-Text-and-Speech-Conversion)

---

