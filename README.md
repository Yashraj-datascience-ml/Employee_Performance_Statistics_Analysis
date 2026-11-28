# 📊 Employee Performance & Promotion Analysis

### Mathematics & Advanced Statistics – Python Practical Project

**An end-to-end statistical analysis of employee performance, salary distribution and promotion probability using Python.**

---

## 📌 Project Overview

This project analyses 4,000 synthetic employee records using Python and Advanced Statistics.

It explores employee salaries, completed projects, working hours, performance scores and promotion outcomes through statistical calculations, probability analysis, data visualization and linear algebra.

## 🎯 Project Objectives

- Calculate Mean, Median and Mode.
- Measure Variance and Standard Deviation.
- Analyse employee promotion probability.
- Perform Conditional Probability.
- Visualize statistical distributions.
- Calculate Skewness and Kurtosis.
- Apply Linear Algebra using employee vectors.
- Extract meaningful statistical insights.

---

## 📂 Dataset Information

**Dataset:** `employee_performance.csv`

| Feature | Description |
|---|---|
| Total Records | 4,000 |
| Total Columns | 8 |
| Employee_ID | Unique employee ID |
| Age | Employee age |
| Salary | Employee salary |
| Projects_Completed | Completed projects |
| Working_Hours | Working hours |
| Performance_Score | Score (0–100) |
| Promotion_Status | Yes / No |
| Department | IT, HR, Finance, Marketing, Sales |

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

---

# 📈 Practical Analysis & Visualizations

## 1️⃣ Central Tendency & Dispersion

Statistical calculations performed:

- Mean of Salary
- Median of Salary
- Mode of Salary
- Variance of Projects Completed
- Standard Deviation of Projects Completed

### Results

| Calculation | Result |
|---|---:|
| Mean Salary | ₹78,599.90 |
| Median Salary | ₹78,339.50 |
| Mode Salary | ₹91,213 |
| Variance | 8.01 |
| Standard Deviation | 2.83 |

---

## 2️⃣ Probability & Events

### Promotion Probability

- Total Employees: 4,000
- Promoted Employees: 1,315
- Not Promoted: 2,685

**Promotion Probability: 32.88%**

### Conditional Probability

`P(Promotion | Performance_Score > 80)`

**Result: 82.17%**

### Department-wise Contingency Table

| Department | Not Promoted | Promoted |
|---|---:|---:|
| Finance | 535 | 247 |
| HR | 560 | 295 |
| IT | 501 | 262 |
| Marketing | 523 | 264 |
| Sales | 566 | 247 |

---

## 3️⃣ Distributions & Visualization

### Histogram of Performance Score with Gaussian Curve

This histogram represents the distribution of employee performance scores. The Gaussian curve provides a normal distribution reference.

![Histogram of Performance Score with Gaussian Curve](Histogram%20Of%20Performance%20Score%20with%20Gaussian%20Curve.png)

### Skewness & Kurtosis of Salary

| Statistical Measure | Result |
|---|---:|
| Skewness | 0.0984 |
| Kurtosis | -0.2776 |

**Interpretation:**
- Salary distribution is approximately symmetrical with slight positive skewness.
- Negative excess kurtosis indicates lighter tails than a normal distribution.

### Q-Q Plot of Projects Completed

The Q-Q Plot compares sample quantiles with theoretical normal quantiles to examine whether the project completion data follows a normal distribution.

![Q-Q Plot of Projects Completed](Q-Q%20Plot%20of%20Projects%20Completed.png)

---

## 4️⃣ Linear Algebra Application

The first five employee records were represented as vectors using Projects Completed and Working Hours.

### Vector Calculation Results

| Calculation | Result |
|---|---:|
| Employee 1 Vector | [10, 28] |
| Employee 2 Vector | [7, 32] |
| Dot Product | 966 |
| Norm 1 | 29.73 |
| Norm 2 | 32.76 |
| Angle Between Vectors | 7.31° |

### Employee Work Vector Visualization

The following graph represents the work vectors of two employees.

![Employee Work Vectors](Employee%20Work%20Vectors.png)

---

# 🔍 Key Findings & Insights

1. Approximately 32.88% of employees received promotions.
2. Employees with Performance Scores greater than 80 had an 82.17% promotion rate.
3. Mean and median salaries are relatively close.
4. Salary distribution shows slight positive skewness.
5. HR has the highest department-wise promotion rate in this generated dataset.

*These findings are based on synthetic educational data and do not establish causal relationships.*

---

## 📁 Repository Structure

```text
Employee_Performance_Statistics_Analysis/
│
├── employee_performance.csv
├── Employee_Performance_Analysis.ipynb
│
├── Employee Work Vectors.png
├── Histogram Of Performance Score with Gaussian Curve.png
├── Q-Q Plot of Projects Completed.png
│
├── Yashraj_Sharma_Employee_Performance_Project_Report.pdf
│
└── README.md
```

---

## 🚀 How to Run the Project

### 1. Clone Repository

```bash
git clone https://github.com/Yashraj-datascience-ml/Employee_Performance_Statistics_Analysis.git
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open Notebook

Open `Employee_Performance_Analysis.ipynb` and execute the cells sequentially.

Make sure the CSV dataset is in the same folder.

---

## 📄 Project Report

The complete PDF report is available in this repository:

`Yashraj_Sharma_Employee_Performance_Project_Report.pdf`

---

## 👨‍💻 Author

**Yashraj Sharma**

Python | Data Science | Statistical Analysis

**Institute:** Red & White Skill Education

**Subject:** Mathematics & Advanced Statistics

---

⭐ Thank you for visiting my project repository!

