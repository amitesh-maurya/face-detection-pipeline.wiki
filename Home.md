# Welcome to the face-detection-pipeline wiki!

## Overview
face-detection-pipeline is a modular face detection project supporting multiple detection backends:

OpenCV Haar Cascades

MTCNN

Dlib HOG/CNN

face_recognition

It features a Gradio web demo UI for quick testing and client demos, as well as a REST API for automation.

## Features
* Multiple Detection Backends – Switch easily between Haar, MTCNN, Dlib, and face_recognition.

* Image & Webcam Support – Upload images or use live camera feed in the demo UI.

* JSON Export – Save annotated detection results for further processing.

* Error-Resilient Pipeline – Refactored code structure with strong logging and exception handling.

* Cross-Platform Support – Works on Windows, macOS, and Linux.

## Getting Started
### 1. Install Requirements

`git clone https://github.com/amitesh-maurya/face-detection-pipeline.git`
`cd face-detection-pipeline`
`pip install -r requirements.txt`

### 2. Run Gradio UI

`python gradio_ui.py`
`Then open: http://localhost:7860/`

API Usage (Optional)
Health Check: GET /api/health

Detect Faces (Upload): POST /api/detect/upload (multipart/form-data)

Detect Faces (JSON): POST /api/detect (JSON payload)

## Roadmap

 Add real-time video stream input in the Gradio UI

 Optimise models for edge devices (OpenVINO / TensorRT)

 Add face tracking support

 CI/CD automation for releases

## Contributing

We welcome contributions!

Fork the repo

Create a feature branch (git checkout -b feature-name)

Commit changes (git commit -m "Add some feature")

Push and create a Pull Request