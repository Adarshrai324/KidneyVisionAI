# 🧠 KidneyVisionAI

An AI-powered kidney tumor detection system built using Deep Learning, Flask, and MLOps tools. This application analyzes CT scan images and predicts the presence of kidney tumors with high accuracy.

---

## 🚀 Project Overview

KidneyVisionAI is a medical imaging project developed to assist in early kidney tumor detection using Convolutional Neural Networks and Transfer Learning techniques.

The project uses a pretrained VGG16 model along with TensorFlow to classify CT scan images and provide real-time predictions through a Flask web application.

---

## ✨ Features

- 🔍 Kidney tumor detection from CT scan images
- 🧠 Deep Learning model using VGG16 Transfer Learning
- 🌐 Flask-based web application
- 📊 MLflow experiment tracking
- 📁 DVC pipeline integration
- ⚡ Real-time image prediction
- 📈 Reproducible ML workflow

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| Python | Programming Language |
| TensorFlow | Deep Learning |
| VGG16 | Transfer Learning Model |
| Flask | Web Framework |
| DVC | Data Version Control |
| MLflow | Experiment Tracking |
| NumPy & Pandas | Data Processing |

---

## 📂 Project Structure

```bash
KidneyVisionAI/
│
├── config/                # Configuration files
├── model/                 # Trained model files
├── src/                   # Source code
├── templates/             # Frontend templates
├── app.py                 # Flask application
├── main.py                # Training pipeline
├── dvc.yaml               # DVC pipeline
├── requirements.txt       # Dependencies
├── setup.py               # Package setup
└── README.md              # Documentation
```

---

## ⚙️ Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/Adarshrai324/KidneyVisionAI.git
cd KidneyVisionAI
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

#### Windows
```bash
venv\Scripts\activate
```

#### Mac/Linux
```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Run Application

```bash
python app.py
```

---

## 📊 Model Performance

- ✅ Validation Accuracy: ~86%
- ✅ Real-time prediction support
- ✅ Transfer learning for improved performance

---

## 🌐 Future Improvements

- Multi-class tumor classification
- Cloud deployment
- Better UI/UX
- User authentication system
- Medical report generation

---

## 👨‍💻 Author

**Adarsh Rai**

GitHub:  
https://github.com/Adarshrai324

---

## 📌 Note

This project is developed for educational and learning purposes in the field of AI-powered medical imaging and MLOps.
