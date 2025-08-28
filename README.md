# 🎓 Student Performance Prediction

This project is a simple **Student Performance Prediction Model** built using **Multiple Linear Regression**.  
The model predicts a student's performance index based on multiple input features such as study hours and test scores.  

---

## 📂 Project Structure
- `Student_Performance.csv` → Dataset (from Kaggle)  
- `Student Perfomance Prediction.ipynb` → Jupyter Notebook with data preprocessing, normalization, model training, evaluation, and predictions  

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

y = w₁x₁ + w₂x₂ + w₃x₃ + w₄x₄ + w₅x₅ + b  

or more generally:  

y = Σ (wₙxₙ) + b 

The model was trained using **gradient descent** from scratch (no scikit-learn).  
Before training, **feature normalization** was applied to ensure all input variables contribute proportionally and to speed up convergence.  

---

## 📊 Results
- **Mean Squared Error (MSE)**: ~4.15  
- **Root Mean Squared Error (RMSE)**: ~2.04  
- **Mean Absolute Error (MAE)**: ~1.62  
- **Coefficient of Determination (R² Score)**: ~0.99  

✅ The model predicts performance index with very high accuracy (typical error ~2 points on a 0–100 scale).  

---
