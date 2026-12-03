# 🏋️ AI-Based Gym Assistant
### Real-Time Exercise Recognition | AI-Powered Pose Estimation | Workout Form Analysis

<p align="center">
  <strong>An intelligent computer-vision-based fitness assistant designed to help users monitor exercise movements, track repetitions, and improve workout form.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10.12-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Computer%20Vision-OpenCV-green?logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Pose%20Estimation-MediaPipe-orange" />
  <img src="https://img.shields.io/badge/Interface-Streamlit-red?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Academic%20Project-informational" />
</p>

---

## 📌 Overview

**AI-Based Gym Assistant** is a computer vision-powered fitness application that analyses human body movements to assist users during exercise sessions.

Traditional workout routines often lack real-time feedback on exercise execution. Incorrect posture, improper movement patterns, and inconsistent repetitions can reduce workout effectiveness and increase the risk of injury.

This project explores how artificial intelligence and computer vision can make fitness monitoring more accessible by using **MediaPipe Pose Estimation and OpenCV** to identify body landmarks, calculate joint angles, analyse movement patterns, and track exercise repetitions.

The system focuses on four fundamental exercises:

- Squats
- Bicep Curls
- Push-ups
- Deadlifts

The objective is to bridge the gap between conventional workout tracking and intelligent, vision-based fitness assistance.

## 🎯 Problem Statement

Most individuals performing workouts without personal trainers have limited access to immediate feedback regarding their exercise posture and movement execution.

Existing manual tracking methods primarily focus on the number of repetitions rather than the quality of each repetition.

This project explores a computer-vision-based approach to:

- Detect human body landmarks from camera input.
- Analyse joint positions and calculate relevant angles.
- Track exercise movements and repetition counts.
- Provide visual indicators to support exercise monitoring.
- Reduce dependence on manual repetition tracking.

## ✨ Key Features

### 1. Real-Time Human Pose Estimation

- Uses MediaPipe Pose to detect human body landmarks.
- Identifies important anatomical keypoints, including shoulders, elbows, wrists, hips, knees, and ankles.
- Visualises detected landmarks and skeletal connections.
- Processes video frames using OpenCV.

### 2. Exercise Recognition and Monitoring

The project focuses on four exercises:

| Exercise | Monitoring objective |
|---|---|
| Squats | Lower-body movement and posture analysis |
| Bicep Curls | Elbow-angle tracking and repetition counting |
| Push-ups | Upper-body movement monitoring |
| Deadlifts | Body landmark extraction and movement analysis |

### 3. Joint Angle Calculation

The system uses geometric calculations to determine angles between three body landmarks.

For three points A, B, and C, the angle at B is calculated using vector orientation:

\[
\theta = |\alpha_1-\alpha_2|
\]

The resulting angle is normalised to the range of 0°–180°.

This enables movement analysis based on changes in joint positions.

### 4. Automated Repetition Counting

The bicep curl implementation uses joint-angle thresholds and movement stages to identify repetitions.

The system tracks:

- Current repetition count.
- Exercise movement stage.
- Changes in elbow angles.
- Left and right arm movement independently.

### 5. Visual Workout Feedback

The computer vision pipeline overlays pose landmarks, skeletal connections, joint angles, and workout statistics on the video feed.

The implementation uses visual indicators to highlight movement conditions.

### 6. Landmark Data Collection

The project also explores collecting pose-estimation data for further analysis.

The Deadlift notebook includes functionality to:

- Extract pose landmarks.
- Capture their X, Y and Z coordinates.
- Record landmark visibility values.
- Assign movement labels.
- Export structured landmark information into CSV files.

This creates a foundation for developing more advanced movement-classification models.

## 🧠 Technical Architecture

The application follows a computer vision-based processing workflow.

```mermaid
flowchart TD
    A[Webcam / Video Input] --> B[OpenCV Frame Processing]
    B --> C[MediaPipe Pose Estimation]
    C --> D[Body Landmark Extraction]
    D --> E[Joint Angle Calculation]
    E --> F[Movement Analysis]
    F --> G[Exercise Monitoring]
    G --> H[Repetition Counter and Stage]
    H --> I[Visual Feedback]
    D --> J[Landmark Data Collection]
    J --> K[CSV Dataset]
```

### Processing Pipeline

1. **Video Acquisition:** Captures frames through a webcam or video source using OpenCV.
2. **Frame Preprocessing:** Converts image frames between BGR and RGB formats for compatibility with MediaPipe.
3. **Pose Estimation:** MediaPipe detects body landmarks and estimates their positions.
4. **Feature Extraction:** Extracts landmark coordinates and visibility information.
5. **Angle Calculation:** Computes joint angles using geometric calculations.
6. **Movement Analysis:** Evaluates changes in joint angles and movement stages.
7. **Feedback Generation:** Displays exercise-related information and movement statistics.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| OpenCV | Video capture, image processing and visualisation |
| MediaPipe | Real-time human pose estimation |
| NumPy | Numerical computations and angle calculations |
| Pandas | Structured data handling |
| Streamlit | Application interface framework |
| Matplotlib | Data visualisation |
| CSV | Pose landmark data storage |
| Jupyter Notebook | Development and experimentation |

## 📂 Repository Structure

```text
AI-Based-Gym-Assistant/
│
├── data/                   # Project data
│
├── dataset/                # Dataset resources
│
├── gui/                    # Application interface components
│
├── models/                 # Model-related resources
│
├── voice_assistant/        # Voice assistant module
│
├── Deadlift1.ipynb         # Deadlift pose detection and
│                           # landmark data collection
│
├── Untitled.ipynb          # Pose estimation, joint-angle
│                           # calculation and rep tracking
│
├── requirements.txt        # Python dependencies
│
├── runtime.txt             # Python runtime specification
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10.12
- Git
- Webcam or video input source
- Working camera permissions
- Jupyter Notebook for notebook-based experimentation

### Step 1: Clone the Repository

```bash
git clone https://github.com/AbhishekBapat10/AI-Based-Gym-Assistant.git
```

### Step 2: Navigate to the Project

```bash
cd AI-Based-Gym-Assistant
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

Note: The dependency file includes both `opencv-python` and `opencv-contrib-python`. If installation produces OpenCV package conflicts, use a compatible single OpenCV distribution.

### Step 5: Run the Notebooks

Install Jupyter if required:

```bash
pip install notebook
```

Launch:

```bash
jupyter notebook
```

Open the relevant notebook to explore pose estimation, exercise monitoring, and landmark collection.

The repository also contains a `gui/` directory and Streamlit dependency. Refer to its application entry-point file for the corresponding Streamlit launch command.

## 🔬 Implementation Highlights

### Pose Landmark Extraction

The project uses MediaPipe's Pose solution to obtain body landmark information.

Each landmark provides:

- X coordinate
- Y coordinate
- Z coordinate
- Visibility score

These values can be used to analyse body positioning and movement patterns.

### Geometric Angle Calculation

Joint angles are computed using the `numpy.arctan2()` function.

The implementation determines the angle between two vectors originating from a common joint.

This technique is useful for analysing movements such as elbow flexion and extension during bicep curls.

### Movement Stage Tracking

The bicep curl implementation uses a state-based approach:

- **Down:** The arm is in its extended position.
- **Up:** The arm reaches the defined flexion threshold.
- **Repetition:** The counter increments when the movement transitions from the down stage to the up stage.

This approach prevents every video frame from being counted as a separate repetition.

## 🚀 Potential Future Enhancements

The project provides a foundation for several further developments:

- Expand exercise recognition across a larger library of workout movements.
- Introduce personalised workout recommendations based on user activity.
- Implement more comprehensive exercise-form correction.
- Add workout history and performance analytics.
- Develop user profiles and individual progress tracking.
- Integrate an AI-powered conversational fitness assistant.
- Introduce adaptive workout recommendations.
- Improve movement classification using machine learning models.
- Add voice-based workout interaction and guidance.
- Develop a more comprehensive real-time fitness dashboard.

## ⚠️ Limitations

- Pose estimation accuracy depends on lighting, camera positioning, visibility, and body orientation.
- Joint-angle thresholds may need adjustment for different users and movement variations.
- The quality of exercise analysis depends on reliable landmark detection.
- Camera-based pose estimation should not be considered a replacement for professional fitness or medical supervision.
- The repository contains experimental Jupyter notebooks; the complete application workflow should be validated before deployment.

## 🎓 Project Information

**Project:** AI-Based Gym Assistant  
**Domain:** Artificial Intelligence, Machine Learning and Computer Vision  
**Primary Technologies:** Python, MediaPipe, OpenCV and NumPy  
**Repository:** [AI-Based-Gym-Assistant](https://github.com/AbhishekBapat10/AI-Based-Gym-Assistant)

## 👨‍💻 Author

**Abhishek Bapat**

- GitHub: [@AbhishekBapat10](https://github.com/AbhishekBapat10)

---

<p align="center">
  <strong>Making fitness smarter through Computer Vision and Artificial Intelligence.</strong>
</p>

<p align="center">
  If you find this project interesting, consider giving the repository a ⭐.
</p>
