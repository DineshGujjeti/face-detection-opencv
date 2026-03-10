# Face Detection using OpenCV

This project implements **face detection using Computer Vision** with the help of the **OpenCV library** and a **Haar Cascade classifier**.  
The model detects human faces in an image and highlights them with a bounding box.

---

## Project Overview

Face detection is one of the most fundamental tasks in computer vision.  
This project uses a pre-trained **Haar Cascade model** to detect faces in an image.

The algorithm scans the image, identifies facial features, and draws rectangles around detected faces.

---

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Google Colab

---

## How the Project Works

1. Load the image using OpenCV.
2. Convert the image to grayscale.
3. Load the Haar Cascade face detection model.
4. Detect faces in the image.
5. Draw rectangles around detected faces.
6. Display the result.

---

## Face Detection Model

The project uses the **Haar Cascade Frontal Face Classifier** provided by OpenCV.

The model detects faces by identifying patterns such as:

- Eyes
- Nose
- Mouth
- Facial structure

---

## Installation

Install OpenCV:

```python
!pip install opencv-python
```

Download the Haar Cascade model:

```python
!wget https://github.com/opencv/opencv/raw/master/data/haarcascades/haarcascade_frontalface_default.xml
```

---

## Example Code

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("image.jpg")

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

faces = face_cascade.detectMultiScale(gray, scaleFactor=1.1, minNeighbors=5)

for (x, y, w, h) in faces:
    cv2.rectangle(img, (x,y), (x+w,y+h), (0,255,0), 2)

plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.show()
```

---

## Example Output

The model detects faces and draws a **green bounding box** around them.

Example result:

```
Image → Face Detected → Rectangle drawn around face
```
---

## Applications

Face detection is widely used in:

- Security systems
- Facial recognition
- Photo tagging
- Attendance systems
- Surveillance systems

---

## Future Improvements

- Implement real-time face detection using webcam
- Improve detection accuracy using deep learning models
- Extend the project to **face recognition**

---
