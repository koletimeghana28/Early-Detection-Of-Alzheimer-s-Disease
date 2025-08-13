# 🧠 Alzheimer’s Disease Prediction

This project predicts the stages of Alzheimer’s disease using **Machine Learning** and **Deep Learning** techniques.  
It combines traditional algorithms like **LightGBM** and **XGBoost** with **Neural Networks** (Keras/TensorFlow) to classify patient data into different stages of the disease.

---

## 📂 Dataset
The dataset is sourced from Kaggle:  
[🔗 Alzheimer’s Disease Dataset](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset)

---

## 📦 Installation

### 1️⃣ Clone the Repository
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
## Install Dependencies
pip install -r requirements.txt
Main dependencies:
numpy==1.21.6
pandas==1.3.5
matplotlib==3.1.1
seaborn==0.10.1
scikit-learn==1.0.2
lightgbm==4.0.0
xgboost==1.6.2
Keras==2.3.1
tensorflow==1.14.0
Django==2.1.7
(Full list in requirements.txt)
▶️ Running the Project
🔹 On Windows
Simply run:
run.bat
🔹 Manually
python main.py
(Replace main.py with the actual entry script name if different)
🧠 Features
✅ Alzheimer’s stage classification using ML/DL models
✅ Data preprocessing & feature engineering
✅ Performance evaluation with accuracy, precision, recall, F1-score
✅ Visualization of model performance
✅ Optional Django web interface for deployment
## 📊 Workflow
Download Dataset from Kaggle and place it in the project folder.
Preprocess Data – handle missing values, normalize, and encode features.
Train Models – LightGBM, XGBoost, and Neural Networks.
Evaluate Performance – confusion matrix, ROC curves, and metrics.
Visualize Results – using Seaborn & Matplotlib.
(Optional) Deploy with Django.
## 📌 Notes
Tested with Python 3.7+.
TensorFlow and Keras versions are pinned for compatibility.
If using Django, update your database settings in settings.py before running the server.
