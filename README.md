# 🏨 Hotel Booking Demand – Data Cleaning & Preprocessing  

## 📌 Project Overview  
This project explores, cleans, and preprocesses a hotel booking dataset to prepare it for predictive modeling (e.g., booking cancellations).  

The workflow is organized into **three phases**:  
1. **Exploratory Data Analysis (EDA)** – Understand data quality, missing values, outliers, and data types.  
2. **Data Cleaning** – Handle missing values, fix data types, remove duplicates, and treat outliers.  
3. **Feature Engineering & Preprocessing** – Create new features and encode categorical variables.  

---

## 🔎 Key Steps  

### Phase 1: EDA  
- Checked dataset shape, data types, duplicates, and summary statistics.  
- Visualized missing values (`missingno`) and outliers (boxplots).  
- Identified issues:  
  - High missingness in `company` & `agent`.  
  - Outliers in `adr`, `booking_changes`, and waiting list days.  
  - Wrong data types (`children`, `agent`, `company`, `reservation_status_date`).  

### Phase 2: Data Cleaning  
- **Missing values:**  
  - `company` & `agent` → filled with `0`.  
  - `country` → filled with `"Unknown"`.  
  - `children` → filled with median.  
- **Duplicates:** removed.  
- **Outliers:** capped using IQR method.  
- **Data types:** corrected (e.g., `reservation_status_date` → datetime, `is_canceled` → boolean).  

### Phase 3: Feature Engineering & Preprocessing  
- Created new features:  
  - `total_guests` = adults + children + babies  
  - `total_nights` = stays in week + weekend nights  
  - `is_family` = Yes/No flag  
- Dropped irrelevant columns: `reservation_status`, `reservation_status_date`.  
- Encoded categorical features:  
  - **One-Hot Encoding:** low-cardinality features (hotel, meal, deposit_type, etc.).  
  - **Frequency Encoding:** high-cardinality features (`country`, `company`).  
- Final cleaned dataset saved as **`cleaned_data.csv`**.  
- Split into train/test sets for modeling.  

---

## ✅ Final Output  
- A clean, well-structured dataset ready for **machine learning models**.  
- Stored in: **`cleaned_data.csv`**  

---

## 📝 Requirements  
- Python 3.x  
- Libraries:  
  - `pandas`  
  - `numpy`  
  - `matplotlib`  
  - `seaborn`  
  - `missingno`  
  - `scikit-learn`  
