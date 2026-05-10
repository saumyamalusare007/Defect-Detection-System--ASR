# ASR SkyCare: Aircraft Damage Detection ✈️

ASR SkyCare is an AI-powered safety system designed to detect structural defects in aircraft, specifically focusing on **dents, scratches, and surface damage**. This project utilizes the **YOLOv11** architecture to provide high-precision localized detection for maintenance and logistics operations at ASR Aviation.

## 🚀 Features
- **Real-time Detection:** Identifies defects on aircraft surfaces from high-resolution imagery.
- **Optimized for Safety:** Configured with a low-confidence floor (0.03) to ensure even subtle damage is flagged for review.
- **Deep Scan Mode:** Includes center-crop logic to filter out background noise (like other aircraft or runway equipment).

## 🛠️ Tech Stack
- **Model:** Ultralytics YOLOv11
- **Platform:** Kaggle (Training) & VS Code (Local Inference)
- **Languages:** Python
- **Libraries:** `ultralytics`, `opencv-python`, `matplotlib`, `pandas`, `ipywidgets`

## 📊 Dataset
The training dataset consists of thousands of labeled images of aircraft damage. Due to the large file size, the dataset is hosted on Google Drive.

- **Download Dataset:** [Click here to access the ZIP file](https://drive.google.com/drive/folders/1WUhB5e4pFU7fddzjmdZjBtOb6A9oSCrd?usp=drive_link)
- **Structure:** The dataset follows the YOLO format with `train`, `val`, and `test` splits.

## ⚙️ Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/ASR-Aviation/ASR-SkyCare-Detection.git](https://github.com/ASR-Aviation/ASR-SkyCare-Detection.git)
   cd ASR-SkyCare-Detection
Install Dependencies:

Bash
pip install -r requirements.txt
Set Up Weights:
Place your best.pt file inside the weights/ directory.

🧠 Usage
To run a detection scan on a single aircraft image, open ASR_Inference_NB.ipynb in VS Code and run the cells, or use the following Python snippet:

Python
from ultralytics import YOLO

# Load the model
model = YOLO('weights/best.pt')

# Run inference
results = model.predict(source='path/to/your/image.jpg', conf=0.25, save=True)

# View results
results[0].show()
📈 Performance
Model Version: YOLOv11n

Epochs Trained: 7/30 (Current)

Mean Average Precision (mAP50): 0.426 (Current)

Developed for ASR Aviation by Saumya Malusare.


---

