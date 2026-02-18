# Module 2 Zindi Challenge – Loan Default Prediction

**Due:** 16 Feb by 9:59  
**Points:** 100  
**Submission:** File upload  
**Availability:** 9 Feb at 10:00 – 17 Feb at 9:59  

---

## 📘 Overview
This repository documents my participation in the **Loan Default Prediction Challenge** on Zindi.  
The objective was to explore the dataset, clean and prepare it for analysis, generate meaningful visualizations, and produce insights that could support predictive modeling in the future.  

Financial institutions face significant risks when loans default. This challenge provided an opportunity to apply Python-based data science skills to understand loan performance and identify potential predictive features.

---

## 🎯 Learning Objectives
- Gain hands-on experience with **data exploration and preprocessing**.  
- Handle missing data and perform **data wrangling**.  
- Apply **data visualization** techniques using Matplotlib.  
- Practice structured analysis before predictive modeling.  

---

## 📁 Dataset Overview
The dataset contains information about:
- Customer IDs  
- Loan amounts  
- Total due amounts  
- Loan term (in days)  
- Loan approval and creation dates  
- Demographic information  
- Loan performance (Good / Bad)  

**Target variable:** `good_bad_flag`  
- **Good** → Loan repaid successfully  
- **Bad** → Loan defaulted or not repaid properly  

---

## 🔧 Tools and Technologies Used
- Python 3.x  
- Jupyter Notebook  
- Pandas  
- NumPy  
- Matplotlib  
- Virtual Environment (venv)  

---

## 🧹 Data Cleaning Steps
- Checked dataset shape and structure  
- Identified missing values using `.isnull()`  
- Handled missing data appropriately (drop, mean, median, mode)  
- Verified column names and consistency  
- Ensured correct formatting for submission file  

---

## 📈 Exploratory Data Analysis (EDA)
The following analyses were performed:

1️⃣ **Loan Performance Distribution**  
- Majority of loans are Good (~78%)  
- About 22% are Bad → indicates class imbalance  

2️⃣ **Loan Amount Distribution**  
- Smaller loans are more common  
- Frequency decreases as loan amount increases  

3️⃣ **Loan Amount vs Performance**  
- Average loan amount for Good loans is slightly higher than for Bad loans  
- Loan size alone does not strongly determine default  

4️⃣ **Term Days Analysis**  
- Average loan term is similar for Good and Bad loans  
- Loan duration may not be a strong predictor alone  

5️⃣ **Loan Ratio Analysis**  
- Loan ratio values between Good and Bad loans are similar  
- Suggests need for additional engineered features  

---

## 📊 Visualizations Created
- Histogram (Loan Amount Distribution)  
- Bar Chart (Loan Performance Counts)  
- Scatter Plot (Loan Amount vs Total Due)  

All visualizations included titles, axis labels, and legends for clarity.  

---

## 📤 Submission Format
Final submission file structured as required:
customerid,good_bad_flag


- Column names matched exactly  
- No extra index column  
- Saved as UTF-8 encoded CSV  

---

## 🤔 Reflection

### Key Insights
- Dataset shows class imbalance (more Good loans than Bad).  
- Loan amount and term alone are not strong indicators of default.  
- Additional demographic and historical features may improve prediction.  

### Challenges Faced
- Handling missing values.  
- Merging multiple datasets.  
- Ensuring correct submission format for Zindi upload.  

### Importance of This Analysis
Exploratory Data Analysis helps:
- Understand dataset structure before modeling.  
- Detect inconsistencies and missing values.  
- Identify potential predictive features.  
- Reduce risk of inaccurate models.  

---

## 📌 Conclusion
This project demonstrates the importance of proper data cleaning, visualization, and structured analysis before predictive modeling.  
The insights gained can support financial institutions in assessing loan risk more effectively.  

---

## 👩‍💻 Author
This work was completed **individually** by **Pauline Onyango** as part of the **Module 2 Zindi Challenge – Loan Default Prediction**.
