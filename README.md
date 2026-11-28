# 📊 Employee Performance & Promotion Analysis

### Mathematics & Advanced Statistics – Python Practical Project

**A statistical analysis of employee performance, salary distribution, and promotion probability using Python.**

---

## 📌 Project Overview

This project focuses on analysing employee performance, salary distribution, completed projects, working hours, and promotion probability using Python and Advanced Statistics.

A synthetic dataset containing **4,000 employee records** is generated and analysed using statistical methods, probability concepts, data visualization, and linear algebra operations.

The project demonstrates how statistical techniques can help explore employee-related data and identify meaningful patterns.

---

## 🎯 Project Objectives

- Analyse employee salary using Mean, Median, and Mode.
- Measure data dispersion using Variance and Standard Deviation.
- Calculate employee promotion probability.
- Perform conditional probability analysis.
- Understand statistical distributions using visualizations.
- Calculate Skewness and Kurtosis.
- Apply basic Linear Algebra operations using employee vectors.
- Extract meaningful insights from the dataset.

---

## 📂 Dataset Information

**Dataset Name:** `employee_performance.csv`

| Attribute | Description |
|---|---|
| Total Records | 4,000 Employees |
| Total Columns | 8 |
| Data Type | Structured CSV Dataset |
| Dataset Category | Synthetic Employee Data |

### Dataset Features

| Column Name | Description |
|---|---|
| Employee_ID | Unique employee identification |
| Age | Employee age |
| Salary | Employee salary |
| Projects_Completed | Number of completed projects |
| Working_Hours | Employee working hours |
| Performance_Score | Performance score (0–100) |
| Promotion_Status | Promotion status (Yes/No) |
| Department | Employee department |

### Departments
- IT
- HR
- Finance
- Marketing
- Sales

---

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Manipulation and Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| SciPy | Statistical Analysis |

---

## 📚 Project Tasks & Implementation

### 1️⃣ Central Tendency & Dispersion

Statistical calculations performed:

- Mean of Salary
- Median of Salary
- Mode of Salary
- Variance of Projects Completed
- Standard Deviation of Projects Completed

### 2️⃣ Probability & Events

- Probability of employees getting promoted.
- Contingency Table between Promotion Status and Department.
- Conditional Probability:

  `P(Promotion | Performance_Score > 80)`

### 3️⃣ Distributions & Visualization

- Histogram of Performance Score with Gaussian Curve.
- Skewness of Salary.
- Kurtosis of Salary.
- Q-Q Plot of Projects Completed.

### 4️⃣ Linear Algebra Application

Using the first five employee records:

- Creation of employee work vectors.
- Dot Product between two employee vectors.
- Calculation of Norm 1 and Norm 2.
- Calculation of angle between two employee vectors.
- Visualization of employee work vectors.

---

## 📈 Key Results & Findings

The following results were obtained from the generated dataset:

| Statistical Measure | Result |
|---|---:|
| Mean Salary | ₹78,599.90 |
| Median Salary | ₹78,339.50 |
| Mode Salary | ₹91,213 |
| Variance | 8.01 |
| Standard Deviation | 2.83 |
| Promotion Probability | 32.88% |
| Conditional Probability | 82.17% |
| Salary Skewness | 0.0984 |
| Salary Kurtosis | -0.2776 |

### Linear Algebra Results

| Operation | Result |
|---|---:|
| Employee 1 Vector | [10, 28] |
| Employee 2 Vector | [7, 32] |
| Dot Product | 966 |
| Norm 1 | 29.73 |
| Norm 2 | 32.76 |
| Angle Between Vectors | 7.31° |

### 🔍 Important Insights

1. Approximately 32.88% of employees received promotions.
2. Among employees with a Performance Score greater than 80, approximately 82.17% received promotions.
3. Mean and median salaries are relatively close.
4. Salary distribution is approximately symmetrical with slight positive skewness.
5. HR has the highest department-wise promotion rate in this generated dataset.

*Note: These findings are based on synthetic educational data. They do not represent actual employee statistics or establish causal relationships.*

---

## 📊 Project Visualizations

The project includes the following statistical visualizations:

1. Histogram of Performance Score with Gaussian Curve.
2. Q-Q Plot of Projects Completed.
3. Employee Work Vectors.

These visualizations help understand data distribution, normality, and vector relationships.

---

## 📁 Repository Structure

```text
Employee_Performance_Statistics_Analysis/
│
├── employee_performance.csv
│
├── Employee_Performance_Analysis.ipynb
│
├── Employee Work Vectors.png
│
├── Histogram Of Performance Score
│   with Gaussian Curve.png
│
├── Q-Q Plot of Projects Completed.png
│
├── Yashraj_Sharma_Employee_Performance_Project_Report.pdf
│
└── README.md
```

---

## 🚀 How to Run This Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/Yashraj-datascience-ml/Employee_Performance_Statistics_Analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Employee_Performance_Statistics_Analysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open `Employee_Performance_Analysis.ipynb` and run the cells sequentially.

Make sure `employee_performance.csv` is present in the same folder.

---

## 📄 Project Report

The complete practical report is available in PDF format:

`Yashraj_Sharma_Employee_Performance_Project_Report.pdf`

It includes:
- Project Overview
- Dataset Description
- Theory Questions and Answers
- Python Practical Calculations
- Statistical Visualizations
- Linear Algebra Applications
- Key Findings and Conclusion

---

## 👨‍💻 Author

**Yashraj Sharma**

Python | Data Science | Advanced Statistics | Data Analysis

---

## 🎓 Academic Project

**Subject:** Mathematics & Advanced Statistics  
**Programming Language:** Python  
**Development Environment:** Jupyter Notebook  
**Institute:** Red & White Skill Education

---

⭐ If you find this project useful, feel free to explore the notebook and its analysis.

**Thank you for visiting this repository!**
