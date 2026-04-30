# 🧠 Behavioral Health Analysis

## 📊 Dashboard Preview

![Dashboard](health_behavioral_preview.png)
## 📌 Overview
This project analyzes the relationship between sleep, stress, physical activity, BMI, and occupation using Power BI.  
The objective is to uncover behavioral patterns that impact overall health and identify high-risk individuals.

---

## 🎯 Objectives
- Analyze the relationship between sleep duration and stress levels  
- Identify occupations with higher stress levels  
- Examine physical activity across BMI categories  
- Explore the distribution of sleep disorders  
- Detect individuals with high-risk health patterns  

---
## 📌 Key Insights

- Individuals with less than 6 hours of sleep show higher stress levels  
- Certain occupations experience significantly higher stress  
- Physical activity is lower in higher BMI categories

---
## 📊 Dashboard Features
- Job vs Stress Level  
- Sleep Duration by Occupation  
- BMI vs Physical Activity  
- Sleep Disorder Distribution  
- Sleep vs Stress Analysis  
- Steps vs Sleep Quality  

---

## 📈 Key Metrics
- Average Sleep: 7.13 hours  
- Average Stress Level: 5.39  
- Average Daily Steps: 6.82K  
- Total Individuals: 374  
- High Risk Individuals: 37  

---

## 🛠️ Tools & Technologies
- Power BI  
- Power Query  
- DAX (Data Analysis Expressions)  
- Microsoft Excel  

---

## 🧹 Data Cleaning Process
- Removed duplicate records  
- Handled missing values  
- Standardized text formats  
- Converted data types  
- Created calculated columns  

---

## 📐 DAX Measures
```DAX
Average Sleep = AVERAGE(Data[Sleep Duration])

Average Stress = AVERAGE(Data[Stress Level])

Total People = COUNT(Data[ID])

High Risk People =
CALCULATE(
    COUNT(Data[ID]),
    Data[Stress Level] > 7
)

## 🔗 Connect With Me
- LinkedIn: https://www.linkedin.com/in/akinyemi-tolulope-9197172a1
