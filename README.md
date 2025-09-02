# 🛍️ Customer Segmentation Analysis  

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)  
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)  
![ML](https://img.shields.io/badge/Machine%20Learning-Clustering-green)  

> Customer segmentation using **Annual Income, Spending Score, and Age** to identify Premium, Regular, and Budget customers.  

---

## 📑 Table of Contents  
- [📌 Overview](#-overview)  
- [📂 Files in Repository](#-files-in-repository)  
- [📊 Visualizations](#-visualizations)  
- [⚙️ Tech Stack](#%EF%B8%8F-tech-stack)  
- [🚀 How to Run](#-how-to-run)  
- [📈 Key Insights](#-key-insights)  
- [📬 Contact](#-contact)  

---

## 📌 Overview  
This project applies **customer segmentation techniques** to divide customers into meaningful groups. Businesses can use these insights to:  
- Target premium customers with personalized offers  
- Retain regular customers with loyalty programs  
- Optimize strategies for budget customers  

---

## 📂 Files in Repository  
- 📓 `customer segmentation.ipynb` → Jupyter Notebook (EDA + ML Model)  
- 🖼️ `KNN model output.png` → Segmentation scatter plot  
- 🖼️ `spending score by age group and income.png` → Income vs age spending  
- 🖼️ `spending score vs age group.png` → Bar plot of spending vs age  
- 🖼️ `spending score distribution by age group.png` → Distribution by age  
- 🖼️ `output.png` → Correlation heatmap  
- 📜 `requirements.txt` → Dependencies  

---

## 📊 Visualizations  

<details>
<summary>📌 Customer Segmentation (KNN Model)</summary>  

![Customer Segments](<img width="695" height="547" alt="KNN model output" src="https://github.com/user-attachments/assets/7f8938f1-bb3a-443d-bacc-5ac8bde01b12" />)

</details>  

<details>
<summary>📌 Spending Score by Age and Income Group</summary>  

![Spending Score by Age Group and Income](<img width="989" height="590" alt="spending score by age group and income" src="https://github.com/user-attachments/assets/d090dce7-c5ee-4aa0-8b0d-9f1852e3ba7e" />
)  
</details>  

<details>
<summary>📌 Spending Score vs Age Group</summary>  

![Spending Score vs Age Group](s<img width="562" height="432" alt="spending score vs age group" src="https://github.com/user-attachments/assets/9e6127df-c62c-41b6-92fa-b1c7fa222ee4" />
)  
</details>  

<details>
<summary>📌 Spending Score Distribution by Age</summary>  

![Spending Score Distribution](<img width="876" height="578" alt="spending score distribution by age group" src="https://github.com/user-attachments/assets/ed74a0c5-0065-40cb-955d-7472914870ab" />
)  
</details>  

<details>
<summary>📌 Correlation Heatmap</summary>  

![Correlation Heatmap](<img width="754" height="659" alt="output" src="https://github.com/user-attachments/assets/ba579444-f63d-4526-964e-81715259ad29" />
)  
</details>  

---

## ⚙️ Tech Stack  
- **Python**: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn  
- **Jupyter Notebook** for analysis and visualization  
- **Machine Learning**: Clustering (KNN/K-Means)  

---

## 🚀 How to Run  

```bash
# 1. Clone the repository
git clone https://github.com/your-username/customer-segmentation.git
cd customer-segmentation

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run Jupyter Notebook
jupyter notebook "customer segmentation.ipynb"

--

## 🚀 How to Run

✔ Customers can be segmented into Premium, Regular, and Budget groups
✔ Younger customers (18–25) have slightly higher spending scores
✔ Income has a strong influence on premium segments
✔ Spending patterns vary significantly by age group
