# 📊 Data Analyst SQL Project

A SQL-based data analysis project that explores real-world Data Analyst job postings to uncover salary trends, in-demand skills, and the most valuable technologies for aspiring data professionals.

---

## 📌 Project Overview

This project analyzes thousands of job postings using PostgreSQL to answer important career-focused questions such as:

- 💰 What are the highest-paying Data Analyst jobs?
- 📈 Which skills are most in demand?
- 💵 Which skills command the highest salaries?
- 🚀 Which skills provide the best combination of demand and salary?

The analysis was performed using SQL on multiple relational datasets containing job postings, companies, and technical skills.

---

# 📊 Project Visualizations

## 🔹 Top Highest-Paying Data Jobs

This chart highlights the highest annual salaries offered for data-related positions.

<p align="center">
  <img src="./assets/top-highest-paying-data-jobs.png" alt="Top Highest-Paying Data Jobs" width="900">
</p>

---

## 🔹 Most In-Demand Skills in High-Paying Data Analyst Jobs

This visualization shows the frequency of technical skills required across the highest-paying Data Analyst job postings.

<p align="center">
  <img src="./assets/most-in-demand-skills.png" alt="Most In-Demand Skills" width="900">
</p>

---

## 🛠️ Technologies Used

- PostgreSQL
- SQL
- VS Code
- Git
- GitHub

---

## 📂 Project Structure

```text
data_job_analyst_project/
│
├── assets/
│   ├── top-highest-paying-data-jobs.png
│   └── most-in-demand-skills.png
│
├── csv_files/
│   ├── company_dim.csv
│   ├── skills_dim.csv
│   └── skills_job_dim.csv
│
├── projectSQL/
│   ├── top_paying_jobs.sql
│   ├── top_paying_job_skills.sql
│   ├── top_demanding_skills.sql
│   ├── top_paying_skills.sql
│   └── optimal_skills.sql
│
├── sql_load/
│   ├── 1_create_database.sql
│   ├── 2_create_tables.sql
│   └── 3_modify_tables.sql
│
├── .gitignore
└── README.md
```

---

# 📊 SQL Analysis Performed

## 1️⃣ Top Paying Jobs

Identifies the highest-paying Data Analyst positions based on annual salary.

**SQL File**

```sql
projectSQL/top_paying_jobs.sql
```

---

## 2️⃣ Skills Required for Top Paying Jobs

Determines the technical skills employers expect for the highest-paying Data Analyst roles.

**SQL File**

```sql
projectSQL/top_paying_job_skills.sql
```

---

## 3️⃣ Most In-Demand Skills

Calculates which technical skills appear most frequently across job postings.

**SQL File**

```sql
projectSQL/top_demanding_skills.sql
```

---

## 4️⃣ Highest Paying Skills

Finds the average salary associated with each technical skill.

**SQL File**

```sql
projectSQL/top_paying_skills.sql
```

---

## 5️⃣ Optimal Skills

Combines salary and demand to identify the most valuable skills for Data Analysts.

**SQL File**

```sql
projectSQL/optimal_skills.sql
```

---

# 📁 Dataset

The project uses publicly available Data Analyst job posting datasets.

### Included Files

- Company Information
- Skills Dataset
- Skills-to-Job Mapping Dataset

### Excluded

```
job_postings_fact.csv
```

This dataset exceeds GitHub's 100 MB file size limit and has been excluded using `.gitignore`.

---

# 🚀 Getting Started

## Clone the Repository

```bash
git clone https://github.com/bhaskarnaikr123-rgb/data_job_analyst_project.git
```

Move into the project directory:

```bash
cd data_job_analyst_project
```

---

## Import the Database

Execute the SQL scripts in the following order:

1. `sql_load/1_create_database.sql`
2. `sql_load/2_create_tables.sql`
3. `sql_load/3_modify_tables.sql`

After importing the data, execute the SQL queries inside the `projectSQL` folder.

---

# 📈 Key Insights

- Identified the highest-paying Data Analyst positions.
- Determined the most in-demand technical skills.
- Measured average salary by skill.
- Identified the optimal skills based on both demand and salary.
- Demonstrated advanced SQL techniques including:
  - JOINs
  - CTEs
  - Aggregate Functions
  - GROUP BY
  - ORDER BY
  - Filtering
  - Window Functions

---

# 🎯 Skills Demonstrated

- SQL Querying
- Data Analysis
- Data Cleaning
- Relational Databases
- PostgreSQL
- Business Insights
- Data Visualization
- Git & GitHub

---

# 👨‍💻 Author

**Bhaskar Naik R**

🔗 GitHub:  
https://github.com/bhaskarnaikr123-rgb

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
