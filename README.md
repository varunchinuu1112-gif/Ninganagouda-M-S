[README.md](https://github.com/user-attachments/files/22581521/README.md)# Ninganagouda-M-S
task 1
[Upl# Customer Personality Analysis – Data Cleaning & Preprocessing

## 📌 Objective
The goal of this task was to clean and preprocess the **Customer Personality Analysis** dataset by handling missing values, duplicates, inconsistent formats, and standardizing the dataset for further analysis.

---

## 🛠 Tools Used
- **Python (Pandas, NumPy)**
- **Jupyter Notebook / Google Colab** (can also be run in any Python IDE)

---

## 🔹 Steps Performed

1. **Loaded Dataset**
   ```python
   import pandas as pd
   df = pd.read_csv("marketing_campaign.csv")
   ```

2. **Handled Missing Values**
   - Checked missing values using `.isnull().sum()`
   - Filled missing `Income` values with **median**
   ```python
   df["Income"].fillna(df["Income"].median(), inplace=True)
   ```

3. **Removed Duplicates**
   ```python
   df = df.drop_duplicates()
   ```

4. **Standardized Text Columns**
   - Fixed inconsistent formatting in `Education` and `Marital_Status`
   ```python
   df["Education"] = df["Education"].str.strip().str.title()
   df["Marital_Status"] = df["Marital_Status"].str.strip().str.title()
   ```

5. **Fixed Date Formats**
   - Converted `Dt_Customer` to `datetime`
   ```python
   df["Dt_Customer"] = pd.to_datetime(df["Dt_Customer"], format="%d-%m-%Y")
   ```

6. **Renamed Columns**
   - Converted all column names to lowercase with underscores
   ```python
   df.columns = df.columns.str.lower()
   ```

7. **Corrected Data Types**
   ```python
   df["year_birth"] = df["year_birth"].astype(int)
   df["income"] = df["income"].astype(int)
   ```

8. **Exported Cleaned Dataset**
   ```python
   df.to_csv("customer_personality_cleaned.csv", index=False)
   ```

---

## ✅ Cleaning Summary
- Missing `Income` values filled with median  
- Duplicates removed  
- Education & Marital Status standardized  
- Customer date converted to `datetime` format  
- Column names cleaned (snake_case)  
- Data types fixed (`year_birth` as int, `income` as int)  

---

## 📂 Deliverables
- `customer_personality_cleaned.csv` → Final cleaned dataset  
- `README.md` → This documentation  

---

## 🚀 Outcome
The dataset is now **clean, consistent, and analysis-ready**. It can be used for **customer segmentation, clustering, and predictive modeling**.
oading README.md…]()
