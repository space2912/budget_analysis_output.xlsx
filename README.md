

## 📌 Project Overview

The **Budget vs Actual Expense Tracker** is a beginner-friendly business analytics project that uses **Python and Excel** to analyze departmental spending. The goal is to identify budget variances, flag overspending departments, and generate automated Excel reports to support financial decision-making.

This project simulates a real-world financial analysis task commonly performed by business analysts and interns.

---

## 🛠️ Tools & Technologies

* **Python**
* **Pandas**
* **Excel**
* **OpenPyXL**

---

## 📂 Project Structure

```
budget-vs-actual-expense-tracker/
│
├── budget_data.xlsx              # Input Excel file with budget & actual expenses
├── budget_vs_actual.py           # Python script for analysis
├── budget_analysis_output.xlsx   # Auto-generated Excel report
└── README.md                     # Project documentation
```

---

## 📑 Input Data (Excel)

The input Excel file (`budget_data.xlsx`) contains a sheet named **Expenses** with the following columns:

| Column     | Description              |
| ---------- | ------------------------ |
| Department | Business department name |
| Budget     | Allocated budget         |
| Actual     | Actual expenses          |

---

## ⚙️ Key Features

* Reads expense data directly from Excel
* Calculates **budget variance**
* Flags departments as **Over Budget** or **Within Budget**
* Generates summary statistics
* Writes cleaned and analyzed data back to Excel automatically

---

## 📈 Output

The script generates an Excel file (`budget_analysis_output.xlsx`) with:

* **Detailed Analysis Sheet** – department-level budget, actual, variance, and status
* **Summary Sheet** – total budget, total actual spending, and overall variance

---

## 🧠 Business Insights Generated

* Identifies overspending departments
* Quantifies total organizational variance
* Automates manual Excel-based financial analysis
* Supports cost control and financial planning


