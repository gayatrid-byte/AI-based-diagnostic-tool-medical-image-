# AI-Based Medical Diagnostic Tool

A powerful AI-driven tool for **medical image analysis** that helps doctors detect diseases from images, visualize anomalies, and generate detailed reports automatically.

The system supports multiple imaging types, leverages **Grad-CAM** for tumor visualization, uses **two ML models** (Brain and Chest), and integrates **LLM-based report generation** for comprehensive patient summaries.

---

## 🚀 Features

- 🩺 **Image Upload & Disease Prediction**
  - Doctors can upload medical images (Brain MRI, Chest X-ray, etc.)  
  - Predicts disease presence using pre-trained ML models  

- 🔍 **Anomaly Detection**
  - Identifies abnormal regions in images  
  - Highlights regions of interest using **Grad-CAM**  

- 🧠 **Multiple ML Models**
  - **Brain model**: detects brain-related anomalies  
  - **Chest model**: detects chest/lung anomalies  

- 📝 **Automated Report Generation**
  - Generates **LLM-based diagnostic reports**  
  - Summarizes predictions, anomalies, and suggested next steps  

- 📊 **Visual Dashboard**
  - Displays uploaded image  
  - Shows heatmap from Grad-CAM highlighting tumor/anomaly location  
  - Includes model predictions and confidence scores  

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Python (Flask / FastAPI) |Node
| ML Models | TensorFlow / PyTorch |
| Visualization | Grad-CAM / Matplotlib / OpenCV |
| Frontend | HTML, CSS, JS  |
| LLM Reports | gemini-pro
| Database PostgreSQL |

---

## ⚙️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/username/ai-medical-diagnostic-tool.git
cd ai-medical-diagnostic-tool
