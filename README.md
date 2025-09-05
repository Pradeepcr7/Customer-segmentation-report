# 🛍️ Customer Segmentation Report (Clustering Project)

🚀 Deployed App: [View on Streamlit](https://customer-segmentation-report-bhrqppwyfu4lsxjokdcjrn.streamlit.app/)

## 📌 Project Overview
Customer segmentation is a key marketing strategy that helps businesses group customers based on similar characteristics.  
In this project, we use **KMeans Clustering** on a mall customer dataset to group customers into meaningful clusters based on their spending patterns and income.

## 📂 Repository Structure
- `Mall_Customers.csv` → Raw dataset
- `orginal_df.csv`, `dataset.csv` → Processed datasets
- `model.ipynb` → Training notebook (EDA + KMeans)
- `frontend.py` → Streamlit app frontend
- `acmodel.pkl` → Trained KMeans model
- `scalar_obj.pkl` → Scaler used for preprocessing
- `requirements.txt` → Required dependencies
- `README.md` → Project documentation

## ⚙️ Tech Stack
- Python 🐍
- Scikit-learn 🤖
- Pandas & NumPy 📊
- Streamlit 🌐
- Matplotlib & Seaborn 📈

## 📊 Methodology
1. Data Preprocessing
   - Handling missing values
   - Feature scaling
2. KMeans Clustering
   - Elbow Method to choose optimal `k`
   - Customer segmentation into groups
3. Deployment
   - Streamlit frontend for interactive predictions


   git clone https://github.com/your-username/Customer-segmentation-report.git
   cd Customer-segmentation-report
