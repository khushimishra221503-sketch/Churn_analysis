# Churn_analysis
# Students Performance Analysis – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on analysing students' academic performance using the Students Performance dataset.

The objective is to explore students' mathematics, reading, and writing scores and understand the relationships between these subjects through statistical analysis and data visualisation.

## Objectives
- Understand the dataset and its features.
- Examine the distribution of students' scores.
- Calculate descriptive statistics.
- Analyse relationships between mathematics, reading, and writing scores.
- Identify patterns and meaningful insights.

## Dataset Information
- **Dataset:** StudentsPerformance.csv
- **Rows:** 1,000
- **Columns:** 8
- **Missing Values:** None
- **Duplicate Records:** None

### Important Features
- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch
- Test Preparation Course
- Math Score
- Reading Score
- Writing Score

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis Performed
- Data inspection and understanding
- Data quality checking
- Descriptive statistical analysis
- Univariate analysis
- Bivariate analysis
- Score distribution analysis
- Correlation analysis
- Data visualisation

## Key Findings

### Average Scores
| Subject | Average Score |
|---|---:|
| Mathematics | 66.089 |
| Reading | 69.169 |
| Writing | 68.054 |

### Correlation Analysis
| Subject Relationship | Correlation |
|---|---:|
| Reading & Writing | 0.9546 |
| Mathematics & Reading | 0.8176 |

1. Reading and writing scores have a very strong positive correlation.
2. Mathematics and reading scores also show a strong positive correlation.
3. The average reading score is higher than the average mathematics and writing scores.
4. The dataset contains no missing values or duplicate records.

## Project Structure
```text
Students-Performance-EDA/
│
├── StudentsPerformance.csv
├── Students_Performance_EDA.ipynb
└── README.md
```

## How to Run
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `Students_Performance_EDA.ipynb` and run the cells.

## Conclusion
This project helped me gain practical experience in data inspection, statistical analysis, correlation analysis, and data visualisation using Python.

It also helped me understand how to identify relationships between variables and convert numerical results into meaningful insights.

---
**Project Type:** Exploratory Data Analysis  
**Level:** Beginner  
**Created using:** Python and Jupyter Notebook
