# YOLOv8 Object Detection Project

This repository contains an object detection project built using YOLOv8 by Ultralytics.  
The project supports training on custom datasets, evaluation, inference, and model export.

---

## Features
- YOLOv8-based object detection
- Custom dataset training
- CPU and GPU (CUDA) support
- Image, video, and webcam inference
- Model export to ONNX, TensorRT, CoreML, and more

---

## Project Structure
.
├── datasets/
│   ├── data.yaml
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   └── labels/
│       ├── train/
│       └── val/
├── runs/
│   └── detect/
├── train.py
├── infer.py
├── requirements.txt
└── README.md

---

## Installation

Clone the repository:
git clone https://github.com/your-username/yolov8-project.git
cd yolov8-project

Create a virtual environment (recommended):
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

Install dependencies:
pip install -r requirements.txt

Or install directly:
pip install ultralytics opencv-python matplotlib

---

## Dataset Format

YOLO format:
images/train/*.jpg  
images/val/*.jpg  
labels/train/*.txt  
labels/val/*.txt  

Label file format:
<class_id> <x_center> <y_center> <width> <height>

All values must be normalized between 0 and 1.

Example data.yaml:
path: datasets  
train: images/train  
val: images/val  

nc: 3  
names: ["class1", "class2", "class3"]

---

## Training

Command line:
yolo task=detect mode=train model=yolov8n.pt data=datasets/data.yaml epochs=100 imgsz=640

Python:
from ultralytics import YOLO  
model = YOLO("yolov8n.pt")  
model.train(data="datasets/data.yaml", epochs=100, imgsz=640)

---

## Inference

Image:
yolo detect predict model=runs/detect/train/weights/best.pt source=image.jpg

Video:
yolo detect predict model=best.pt source=video.mp4

Webcam:
yolo detect predict model=best.pt source=0

---

## Results

All training outputs are saved in:
runs/detect/train/

Includes:
- Precision and Recall
- mAP@0.5 and mAP@0.5:0.95
- Confusion Matrix
- Training loss curves

---

## Model Export

Export to ONNX:
yolo export model=best.pt format=onnx

Supported formats:
ONNX, TensorRT, OpenVINO, CoreML, TFLite

---

## Hardware
- GPU: NVIDIA (CUDA supported)
- RAM: 8GB or more
- Training supported on local machine and Kaggle

---

## References
Ultralytics YOLOv8 Documentation: https://docs.ultralytics.com

---

## License
MIT License

---

## Acknowledgements
Ultralytics Team and the open-source community
