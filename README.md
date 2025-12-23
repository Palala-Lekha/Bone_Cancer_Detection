# Identifying Bone Cancer using X-Ray Images

A Deep Learning-based medical imaging system designed to assist healthcare professionals in detecting and segmenting bone tumors from X-ray scans using Convolutional Neural Networks (CNN).

## 📊 Overview

Early detection of bone tumors is critical for effective treatment. This project utilizes computer vision techniques to:
1. Pre-process raw X-ray images to remove noise and enhance contrast.
2. Segment potential tumor regions.
3. Classify scans into "Cancer Detected" or "No Cancer Detected" using a trained CNN model.

## 🚀 Features
- CNN Architecture: Optimized for medical image classification.
- Image Segmentation: Highlights the specific area affected by the tumor.
- Interactive GUI: Built with Tkinter for easy dataset uploading and real-time classification.
- Visual Analytics: Generates training accuracy and loss graphs to monitor model performance.

## 🛠️ Technologies Used

- Python 3.8.5
- Keras & TensorFlow: For building and training the CNN model.
- OpenCV (cv2): For image processing and tumor segmentation.
- Scikit-Learn: For dataset splitting and performance metrics.
- Tkinter: For the desktop application interface.
- seaborn & Matplotlib: For data visualization and training graphs.

## 📂 Project Structure

- `BoneCancer.py`: The main application script and GUI.
- `Model/`: Directory containing the pre-trained `.json` and `.h5` model files.
- `newreq.txt`: Complete list of Python dependencies.
- `run.bat`: A batch script to install requirements and launch the app instantly.

## 🔧 Installation & Setup

### 1. Clone the repository
```bash
git clone [https://github.com/Palala-Lekha/Bone_Cancer_Detection.git](https://github.com/Palala-Lekha/Bone_Cancer_Detection.git)
cd Bone_Cancer_Detection

```

### 2. Automatic Setup (Windows)

Simply double-click the `run.bat` file. This will automatically install the necessary libraries and start the application.

### 3. Manual Setup

If you prefer manual installation, run:

```bash
pip install -r newreq.txt
python BoneCancer.py

```

## 📝 How to Use

1. Upload Dataset: Click the "Upload Cancer X-Ray Images Dataset" button to load your image data.
2. Preprocessing: Click "Dataset Preprocessing" to clean and extract features from the images.
3. Train/Load Model: Click "Trained CNN Bone Cancer Detection Model" to initialize the neural network.
4. Classification: Click "Bone Cancer Segmentation & Classification", select a specific X-ray image, and the system will provide the diagnosis.

## 📈 Model Performance

The system achieves high precision and recall, ensuring minimal false negatives—which is vital in medical diagnostics.

## 📧 Contact

* Email: reddyplekha@gmail.com

```
