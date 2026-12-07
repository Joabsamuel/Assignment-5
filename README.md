# Customer Segmentation & Cohort Retention Analysis (Assignment 5)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joabsamuel/Assignment-5/blob/main/Untitled7.ipynb)

## 📌 Project Overview
In this assignment, I practiced basic customer analytics using Python. I worked with a small 5-row customer order dataset to understand two important business concepts:
1. **RFM Analysis** (Recency, Frequency, Monetary) to group customers based on their buying habits.
2. **Cohort Analysis** to check how many customers come back to buy again in the following months.

---

## 🛠️ Tools & Libraries Used
- **Python 3** (Google Colab)
- **Pandas & NumPy** – for data cleaning, grouping, and calculations
- **Matplotlib & Seaborn** – for creating the bar chart and retention heatmap

---

## 📋 Step-by-Step Workflow

### Step 1: Dataset Creation & Cleaning
- Created a 5-row sample dataset with `Order_ID`, `Customer`, `Order_Date`, and `Amount_Rs`.
- Removed duplicates/missing values, converted dates into proper datetime format, and extracted the `Order_Month`.

### Step 2: RFM Customer Segmentation
Using **2026-03-25** as the reference date, I calculated:
- **Recency:** How many days ago the customer placed their last order.
- **Frequency:** How many total orders they made.
- **Monetary:** Total amount (in ₹) they spent.

Based on simple rules, customers were labeled as **Champion**, **Loyal Customer**, or **At Risk**:

| Customer | Recency (Days) | Frequency | Monetary (₹) | Segment |
| :--- | :---: | :---: | :---: | :--- |
| **Arun** | 5 | 2 | 5500 | Champion |
| **Karthik** | 7 | 2 | 3700 | Loyal Customer |
| **Priya** | 69 | 1 | 800 | At Risk |

### Step 3: Cohort Retention Analysis
- Found each customer's first purchase month (`Cohort_Month`).
- Tracked their repeat purchases in Month 0, Month 1, and Month 2 to calculate the retention percentage:

| Cohort Month | Month 0 | Month 1 | Month 2 |
| :--- | :---: | :---: | :---: |
| **2026-01** | 100.0% | 0.0% | 50.0% |
| **2026-02** | 100.0% | 100.0% | 0.0% |

### Step 4: Visualizations
- **Bar Chart:** Shows total spending by each customer along with their RFM segment.
- **Heatmap:** Visualizes the cohort retention percentages across months.

---

## 🚀 How to Run This Notebook
1. Click the **Open In Colab** badge above to open `Untitled7.ipynb` directly in Google Colab.
2. Run the code cell to see the tables and charts.
