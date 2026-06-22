# Fitness_Club_Sales_Analysis
An end-to-end Exploratory Data Analysis (EDA) project on premium health and fitness club transaction data to uncover customer demographics, purchasing behaviors, and key business revenue drivers using Python (Pandas, NumPy, Matplotlib, and Seaborn).
# Gym Member Transaction & Wellness Analytics

An Exploratory Data Analysis (EDA) project that uncovers purchasing behavior, demographic trends, and revenue drivers for a premium Fitness Club & Wellness Center. This project is built using Python, Pandas, Seaborn, and Matplotlib.

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Key Insights & Conclusions](#key-insights--conclusions)
- [Data Cleaning & Preprocessing](#data-cleaning--preprocessing)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Technologies Used](#technologies-used)

## 🔍 Project Overview
Understanding customer demographics and purchasing patterns is vital for wellness centers to optimize marketing, personal training recruitment, and membership retention. This repository contains an end-to-end data analysis pipeline that profiles high-value club members, identifies top-grossing fitness services/products, and highlights key regional markets.

## 📊 Dataset Description
The analysis utilizes **`Fitness_Club_Sales_Data.csv`**, which contains transactional records for 11,251 fitness club members. The key attributes include:
*   **User_ID / Cust_name**: Unique identifiers and names for club members.
*   **Gender / Age / Age Group**: Demographic breakdowns across 7 distinct age brackets.
*   **Marital_Status**: Binary indicator where `0` represents single and `1` represents married members.
*   **State / Zone**: Geographic location data mapped across major US regions (West, South, Northeast, Midwest).
*   **Occupation**: Industry sector of the member (e.g., Tech, Healthcare, Finance).
*   **Product_Category**: Fitness offerings including Membership Plans, Personal Training, Apparel, and Electronics.
*   **Orders / Amount**: Quantity purchased and total revenue generated per transaction.

## 📈 Key Insights & Conclusions

### 1. Gender Dynamics
*   **Insight:** Female club members represent the largest customer base and possess significantly stronger purchasing power. 
*   **Data:** Females contributed over **$60.5M** in total wellness expenditures, compared to roughly **$48.2M** from male members.

### 2. High-Value Demographics
*   **Insight:** Young professionals aged **26-35** form the absolute powerhouse consumer bracket, generating over **$40.2M** in sales.
*   **Insight:** Married individuals outspend single members. When cross-referenced with gender, **married women** emerge as the single most lucrative target audience.

### 3. Geographic & Occupational Drivers
*   **Insight:** **California**, **Texas**, and **New York** are the top three revenue-generating states.
*   **Insight:** Corporate professionals working in **Technology**, **Healthcare**, and **Finance** are highly predisposed to wellness spending, with Tech workers contributing over **$24.8M**.

### 4. Product Performance
*   **Insight:** Long-term and high-ticket service packages like **Membership Plans** and **Personal Training** dominate the facility's revenue streams. Physical items are led primarily by **Fitness Electronics** (smart trackers/wearables).

> 💡 **Final Executive Summary:** Married women aged 26-35 living in California, Texas, or New York, who work in Technology, Healthcare, or Finance sectors, represent the club's highest-value segment and are the primary buyers of long-term Memberships and Personal Training packages.

## 🛠️ Data Cleaning & Preprocessing
The raw dataset contains realistic data anomalies handled step-by-step in the notebook:
1.  **Removing Blank Attributes:** Stripped out completely empty tracker columns (`Status` and `unnamed1`).
2.  **Imputation/Removal:** Dropped 12 rows containing missing values in the critical `Amount` column to protect data integrity.
3.  **Data Type Conversion:** Standardized transaction `Amount` from floats into clean, memory-efficient integers.

<img width="1599" height="899" alt="IMG-20260622-WA0000" src="https://github.com/user-attachments/assets/ab9c658c-1c39-4174-a9a9-148802e3e551" />


## 📁 Project Structure
```text
├── Fitness_Club_Sales_Data.csv   # Raw transactional dataset
├── Fitness_Club_Sales_Analysis.ipynb # Jupyter Notebook containing EDA and plots
└── README.md                     # Project documentation

