# 🌿 AI Plant Disease Detection System

A Deep Learning-based web application that detects plant leaf diseases using Transfer Learning (InceptionV3).

---

## 🚀 Features

- Detects:
  - ✅ Healthy Leaves
  - 🍂 Rust Infection
  - 🌫 Powdery Mildew
- Confidence score display
- Full probability breakdown
- Low-confidence detection handling
- Interactive Flask-based UI

---

## 📦 Download Trained Model

Due to GitHub file size limitations, the trained model file is hosted separately.

Download here:

[Download best_model.keras](https://drive.google.com/file/d/15kQPeEwJHHPLA3cAS6TFh2HMksyL8SOA/view?usp=drive_link)

Place the file in the project root directory before running the app.

---

## 🧠 Model Details

- Architecture: InceptionV3 (Transfer Learning)
- Input Size: 299x299
- Training Images: 1322
- Validation Images: 60
- Test Images: 150
- Final Test Accuracy: **96.67%**

The model was trained using data augmentation and fine-tuning for improved generalization.

---

## 📊 Model Performance

Test Accuracy: **96.67%**

Confusion Matrix Summary:

| Class     | Precision | Recall |
|-----------|-----------|--------|
| Healthy   | 0.93      | 1.00   |
| Powdery   | 0.98      | 0.92   |
| Rust      | 1.00      | 0.98   |

The model shows strong generalization on unseen test data.

---

## 🖥️ Tech Stack

- Python
- TensorFlow / Keras
- OpenCV
- Flask
- HTML / CSS
- Scikit-learn
- Matplotlib

---

## 📂 Project Structure

```
plant-disease-detection/
│
├── app.py
├── train_model.py
├── test_model.py
├── requirements.txt
├── .gitignore
│
├── templates/
│   └── index.html
│
├── static/
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/nikhilmore43/plant-disease-detection.git
cd plant-disease-detection
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Download Trained Model

Download `best_model.keras` from the link above and place it inside the project root directory.

---

### 5️⃣ Run the Application

```bash
python app.py
```

Open your browser and go to:

```
http://127.0.0.1:5000/
```

---
