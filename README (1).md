# **Data Cleaning and Preprocessing \- Task 1**

### **Objective**

The primary objective of this project was to clean and preprocess a raw dataset (adult 3 (1).csv) as part of the Elevate DATA ANALYST INTERNSHIP program. The goal was to transform the raw data, which contained missing values, inconsistent formatting, and duplicate records, into a clean and structured format suitable for analysis or modeling.

### **Dataset**

The dataset used for this task is adult 3 (1).csv, which contains various demographic and income-related information.

### **Tools and Technologies**

* **Python:** The core programming language used.  
* **Pandas:** A powerful data analysis and manipulation library in Python.

### **Data Cleaning Steps**

The following steps were performed to clean and prepare the dataset:

1. **Column Renaming:** Column headers were standardized by converting them to lowercase and replacing hyphens (-) with underscores (\_) for easier access and manipulation in pandas.  
2. **Handling Missing Values:** Missing values, which were represented by a ? character, were identified and replaced with the mode (most frequent value) of their respective categorical columns (workclass, occupation, and native\_country).  
3. **Removing Duplicate Rows:** The dataset was checked for duplicate records, and all 53 duplicate rows were removed to ensure data integrity.  
4. **Data Type and Consistency Check:** The data types of all columns were verified to be appropriate. Additionally, the unique values in categorical columns were checked for any inconsistencies or typos.

### **Project Deliverables**

This repository contains the following deliverables:

* data\_cleaning\_script.py: The Python script that performs all the data cleaning and preprocessing steps.  
* cleaned\_dataset.csv: The final cleaned dataset ready for further analysis.  
* README.md: This document, providing an overview of the project.

### **Conclusion**

By completing this task, a strong understanding of essential data preprocessing techniques was demonstrated. The resulting cleaned dataset is now prepared for advanced data analysis and machine learning applications.