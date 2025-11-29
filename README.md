🤟 Sign Language Recognition using Spatiotemporal CNN + MediaPipe

A real-time system that recognizes sign language gestures from video input using MediaPipe for landmark extraction and a custom Spatiotemporal Convolutional Neural Network (CNN) to learn temporal hand–body movement patterns.

🎯 Project Overview

This system enables communication between individuals who use sign language and those who do not.
The user performs a sign using hand gestures, and the system recognizes it and displays the meaning on-screen in real time.

✅ Goal

Classify videos into 10 sign classes based on hand and body movement patterns.

(You can list your 10 classes here if you want—just tell me the names.)

🧠 How the Project Works (Step-by-Step)

1. Preprocessing (main.ipynb)

a. MediaPipe Landmark Extraction

Converts raw videos into “skeleton videos” using MediaPipe.

Stored in: data/Days_and_Time_skeleton/

Function: use_mediapipe() from mediapipe/mp.py

b. Frame Extraction + Feature Preparation

Extracts 30 frames per video.

Creates NumPy array X.npy with shape (num_videos, 30, height, width, 3)

Done via combine_features() in feature_extraction/feature_extraction.py

c. Label Assignment

Labels based on folder names.

Saved in y.npy.

2. Train/Validation/Test Split

80% training + validation

20% testing

90/10 split inside training for validation

3. Model Training

Defined in models/model.py

Learns spatial + temporal patterns

Input shape: (30, height, width, 3)

Output: my_sign_model.h5

4. Real-Time Inference (userInterface.py)

Uses webcam for live frame capture

Applies MediaPipe and collects 30-frame sequences

Model predicts the gesture in real time

💻 Project Requirements
🔧 Hardware

A working Webcam

🧰 Software

OS: Windows 8 or later

IDE: Jupyter Notebook

Language: Python 3.9

📦 Python Libraries

opencv-python

numpy

tensorflow

keras

mediapipe

matplotlib

seaborn

scikit-learn

📦 Setup Instructions

1. Clone the Repository
   git clone https://github.com/your-username/your-repo
   cd your-repo

2. Install Dependencies
   pip install numpy scikit-learn seaborn matplotlib opencv-python mediapipe tensorflow

3. Run the System
   %run ./userInterface.py

4. Using the System

Use the spacebar to record your sign.
The predicted class will be shown in the top-right of the screen.

📁 Folder Structure
isl-organised/
│
├── main.ipynb  
├── userInterface.py  
│
├── feature_extraction/
│ └── feature_extraction.py  
│
├── mediapipe/
│ └── mp.py  
│
├── models/
│ └── model.py  
│
├── data/
│ ├── Raw/ # Your 10 raw gesture video folders
│ └── Skeleton/ # MediaPipe skeleton data
│
├── X.npy  
├── y.npy  
├── my_sign_model.h5  
└── README.md

📊 Model Details

Type: 3D Spatiotemporal CNN

Input: (30 frames, height, width, 3)

Output: One of 10 gesture classes

🔮 Future Improvements

Add more vocabulary

Add text-to-speech

Make a mobile app

Optimize model

Deploy as web app
