# 🎓 Student Performance Prediction

This project is a simple **Student Performance Prediction Model** built using **Multiple Linear Regression**.  
The model predicts a student's performance index based on multiple input features such as study hours and test scores.  

---

## 📂 Project Structure
- `Student_Performance.csv` → Dataset (from Kaggle)  
- `Student Perfomance Prediction.ipynb` → Jupyter Notebook with data preprocessing, model training, evaluation, and predictions  

---

## ⚙️ Technologies Used
- Python 3  
- NumPy  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

---

## 🧠 Model
This is a **Multiple Linear Regression** model:

\[
y = w_1x_1 + w_2x_2 + w_3x_3 + w_4x_4 + b
\]

Where:  
- \(x_1, x_2, \dots\) are the input features  
- \(w\) are the learned weights  
- \(b\) is the bias  

The model was trained using **gradient descent** from scratch (no scikit-learn).  

---

## 📊 Results
- **MSE**: ~4.15  
- **RMSE**: ~2.04  
- **MAE**: ~1.62  
- **R²**: ~0.99  

✅ The model predicts performance index with very high accuracy (typical error ~2 points on a 0–100 scale).  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/OneAboveAll7/Simple-Student-Performance-Prediction-Model.git
   cd Simple-Student-Performance-Prediction-Model
