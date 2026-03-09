# 💧 Water Quality Prediction using Machine Learning

A machine learning project that predicts **water potability (safe or unsafe for drinking)** using physicochemical parameters such as pH, hardness, turbidity, and dissolved solids.  
The project applies **data preprocessing, exploratory data analysis, and classification algorithms** to support AI-based sustainable water monitoring.

---

## 📌 Project Overview

Access to clean drinking water is a critical global issue. This project uses **machine learning techniques** to analyze water quality parameters and predict whether water is **safe for human consumption**.  

The model is trained on a **Water Potability dataset** containing various chemical and physical attributes of water samples.

---

## ⚙️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## 📊 Machine Learning Algorithms

The following models were implemented and compared:

- Logistic Regression  
- Random Forest Classifier  

Model performance was evaluated using:

- Accuracy Score  
- Confusion Matrix  
- Classification Report  

---

## 🧪 Dataset Features

The dataset contains physicochemical properties of water samples.

| Feature | Description |
|------|-------------|
| pH | Measure of acidity or alkalinity |
| Hardness | Mineral concentration |
| Solids | Total dissolved solids |
| Chloramines | Disinfectant levels |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity |
| Organic Carbon | Organic matter content |
| Trihalomethanes | Chemical byproducts of disinfection |
| Turbidity | Cloudiness of water |
| Potability | Target variable (1 = Safe, 0 = Unsafe) |

---

## 🔄 Machine Learning Workflow

1. Data Collection  
2. Data Cleaning & Missing Value Handling  
3. Exploratory Data Analysis  
4. Feature Scaling  
5. Model Training  
6. Model Evaluation  
7. Water Quality Prediction  

---

## 📈 Example Outputs

- Logistic Regression Accuracy  
- Random Forest Accuracy  
- Confusion Matrix Visualization  
- Feature Importance Graph  

These outputs help identify which parameters most influence **water safety predictions**.

---

## 🚀 How to Run the Project

### 1. Clone the repository

git clone https://github.com/sathvik222-3/water-quality-prediction-ml.git

### 2. Navigate to project directory

cd water-quality-prediction-ml

### 3. Install dependencies

pip install -r requirements.txt

### 4. Run the program

python water_quality_prediction.py

---

## 📂 Project Structure

water-quality-prediction-ml  
│  
├── dataset/  
│   └── water_potability.csv  
│  
├── water_quality_prediction.py  
├── requirements.txt  
└── README.md  

---

## 🎯 Key Outcomes

- Built a machine learning pipeline for water potability prediction  
- Compared multiple classification algorithms  
- Visualized model performance using confusion matrices  
- Identified important features influencing water quality  

---

## 📚 Future Improvements

- Deploy the model as a **web application using Streamlit**  
- Add **real-time water quality monitoring**  
- Integrate **IoT sensor data**

---

## 👨‍💻 Author

Sathvik Reddy  

