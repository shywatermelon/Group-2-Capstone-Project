# Thermal Weapon Detection System

A deep learning-based thermal weapon detection system that integrates multiple advanced object detection models, supporting real-time video analysis and image detection.

## 🌟 Key Features

- **Multi-Model Support**: Integration of YOLOv8 and RetinaNet, two state-of-the-art object detection models
- **Real-time Detection**: Support for real-time video stream and image weapon detection
- **Thermal Optimization**: Detection algorithms specifically optimized for thermal imaging data
- **Dual Interface**:
  - Web Interface: Flask-based web application
  - Desktop GUI: PyQt5-based local application
- **High Performance**: GPU acceleration support, optimized inference speed

## 🛠️ System Requirements

- Python >= 3.8
- PyTorch >= 1.8
- CUDA support (recommended for GPU acceleration)
- Other dependencies listed in requirements.txt

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/shywatermelon/capstone.git
cd capstone
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download pre-trained models:
- YOLOv8 model location: `OD/runs/detect/train/weights/best.pt`
- RetinaNet model location: `retinanet-pytorch-master/logs/best_epoch_weights.pth`

## 🚀 Usage

### Web Interface

1. Start the web server:
```bash
cd app
python main.py
```

2. Open browser and visit: `http://localhost:5000`

### Desktop Application

Run the desktop GUI application:
```bash
python thermal_gui.py
```

### Model Training

Train a new model:
```bash
cd OD
python train.py
```

### Model Testing

Test model performance:
```bash
cd OD
python test.py
```

## 🎯 Detection Targets

The system can detect the following types of weapons:
- Knife
- Handgun
- Grenade
- Mobile device

## 📁 Project Structure

```
cap/
├── app/                    # Web application main directory
│   ├── main.py            # Flask web server
│   ├── templates/         # Web page templates
│   └── static/           # Static resources
├── OD/                    # Object detection model training
│   ├── train.py          # Training script
│   ├── test.py           # Testing script
│   └── runs/detect/train/ # Trained models
├── retinanet-pytorch-master/ # RetinaNet model implementation
└── thermal_gui.py         # Desktop GUI application
```

## 🔧 Configuration

### Training Configuration
- Batch size: 32
- Image size: 640x640
- Training epochs: 200
- Device: GPU (CUDA)

### Detection Configuration
- Supports multiple input sources:
  - Real-time camera detection
  - Video file detection
  - Image detection
  - Batch detection for image folders
- Output format: H264 encoded video

## 📝 Notes

- Ensure sufficient GPU memory for model inference
- Supported video format: MP4
- Web application upload file size limit: 16MB
- Recommended to configure CUDA_VISIBLE_DEVICES when using GPU for training

