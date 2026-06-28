# Bangalore Tech Salary Decoder 📊
## Project Overview

The **Bangalore Tech Salary Decoder** is a data analytics project that explores salary trends among Bengaluru tech professionals.  
The project focuses on transforming raw salary data into meaningful insights about roles, skills, experience levels, and company types.

Using Python and data analysis techniques, this project identifies salary patterns and helps understand factors influencing compensation in the technology industry.

---

## Objectives

- Analyze salary distribution across different tech roles
- Understand how experience impacts CTC growth
- Identify skills that provide salary advantages
- Compare salary differences across company types
- Detect professionals earning below their market benchmark

---

## Dataset

The dataset contains information about Bengaluru tech professionals including:

- Role / Job title
- Experience level
- Education level
- Current CTC
- Previous CTC
- Skills
- Company type
- Location

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Loading & Inspection

Performed:
- CSV loading
- Dataset structure analysis
- Data type checking
- Missing value analysis
- Duplicate record detection

---

### 2. Data Cleaning

Steps performed:

- Converted column names into snake_case format
- Standardized role names
- Standardized company type and education categories
- Converted CTC values into LPA format
- Handled missing values
- Removed duplicate records

---

### 3. Exploratory Data Analysis

Analyzed:

### Role-wise Salary Distribution
Calculated:
- Median CTC
- Mean CTC
- Minimum CTC
- Maximum CTC

### Experience Salary Growth

Grouped SDE Backend professionals into:

- 0-1 years
- 2-3 years
- 4-5 years
- 6+ years

and analyzed salary growth.

### Skill Premium Analysis

Compared salary differences for skills such as:

- AWS
- ML
- System Design
- Kubernetes
- Deep Learning
- Microservices

### Company Type Analysis

Compared salary patterns across:

- Unicorn
- MNC
- Mid-size
- Early-stage companies

---

## Key Insights

- Salary varies significantly across technology roles, with higher-paying roles showing stronger median CTC values.
- Experience has a strong impact on salary growth, especially for SDE Backend roles.
- Certain technical skills provide additional salary advantages.
- Company type influences compensation levels for similar roles.
- Salary benchmarking helps identify professionals earning below market expectations.

---

## Project Structure
Bangalore-Tech-Salary-Decoder/

│
├── data/
│ └── bangalore_tech_salaries.csv
│
├── notebooks/
│ └── salary_analysis.ipynb
│
├── README.md
│
└── requirements.txt
