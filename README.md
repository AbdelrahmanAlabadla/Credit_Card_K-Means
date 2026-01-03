# 💳📊 Credit Card Customer Segmentation
![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)  
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-1.2-orange?logo=scikit-learn)  
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)  
![License](https://img.shields.io/badge/License-MIT-green)  

End-to-end ML project | **K-Means Clustering** for segmenting credit card customers  
Built by Abdelrahman Alabadla • Jan 2026  
Email: abdelrahmanalabadla@gmail.com  

---

## 🚀 Project Overview
Segments customers based on **credit behavior** and **engagement** using **K-Means clustering**. Demonstrates a full ML pipeline:  

- Loading & inspecting dataset  
- Handling missing values & cleaning data  
- Selecting relevant features: credit and engagement metrics  
- Scaling features with **StandardScaler**  
- Determining optimal clusters using the **elbow method**  
- Training **K-Means** model & assigning cluster labels  
- Visualizing clusters and centroids  
- Mapping clusters to meaningful customer segment names  

---

## 📁 Dataset – Credit_Card_Customer_Data[1].csv
Dataset contains credit card customer information:  

| Feature               | Description |
|-----------------------|------------|
| Avg_Credit_Limit      | Average credit limit of the customer |
| Total_Credit_Cards    | Number of credit cards held |
| Total_visits_online   | Number of times customer visited online banking |
| Total_calls_made      | Number of calls made to customer support |

> **Note:** Large datasets may need sampling or compression for GitHub upload.

---

## 📊 Clustering & Results
- **Model:** K-Means Clustering  
- **Number of clusters:** 3 (determined using the elbow method)  

**Cluster Names & Descriptions:**

| Cluster Name       | Description |
|-------------------|------------|
| Medium             | Average customers with moderate engagement and credit usage |
| Premium Online     | Highly engaged online users with higher credit limits |
| High Support       | Customers frequently contacting support, moderate credit usage |

**Cluster Centers (Original Scale):**  
`[centers printed after inverse scaling]`

---

## 💡 Observations
- `Premium Online` cluster: highest credit limits & online engagement  
- `High Support` cluster: high support calls, moderate usage  
- `Medium` cluster: typical customers with average metrics  

---

## 💻 Technologies Used
- Python 3.x  
- pandas, NumPy  
- Scikit-learn (`KMeans`, `StandardScaler`)  
- Matplotlib / Seaborn for visualization  
- Jupyter Notebook  

---
