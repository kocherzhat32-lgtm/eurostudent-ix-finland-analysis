# Finnish Higher Education: Stress, Study Obstacles & Internships (EUROSTUDENT IX, FSD4129)

[![Python](https://img.shields.io/badge/Python-3.14%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-%23150458.svg)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A short exploratory data analysis project based on **EUROSTUDENT IX: Finland 2025 (FSD4129)**. It looks at student stress, financial difficulty, study obstacles, and internship patterns in Finland and abroad.

---

## 📌 Project Overview

This repository contains the notebooks and charts for my LinkedIn mini-analyses on Finnish higher education students.

- **Data Source:** **EUROSTUDENT IX: Finland 2025 (FSD4129)** from the Finnish Social Science Data Archive (FSD). *(Raw microdata and `.parquet` files are excluded from this repository to respect data access rules).*
- **Scope:** Higher education in Finland (Universities and AMK sectors) — sector comparisons, study barriers, preparatory courses, and internships (Finland vs. abroad, paid vs. unpaid).

---

## 🛠️ Tech Stack & Methodology

- **Tools:** Python, `Pandas`, `NumPy`, `Matplotlib`, Jupyter Notebook.
- **Methodology notes:**
  - **Study obstacles** are shown as unweighted shares across all rows (`n = 5,779`).
  - **Sector comparisons** (University vs. AMK) use valid answers within each sector, so percentages can differ from overall barrier shares.

---

## 💡 Key Takeaways

- **Stress & balance:** Study stress is high in both sectors (**60.2%** University, **57.9%** AMK), and life-balance stress affects roughly half of students (**49.6%** AMK, **46.8%** University).
- **Financial difficulty vs. barrier:** High financial difficulty is higher among AMK students (**30.8%** vs. **24.5%**). As a study barrier across all rows (`n = 5,779`), finances sit at **20.7%**.
- **Top study obstacles (unweighted, `n = 5,779`):** work commitments (**32.3%**), course workload and difficulty (**28.7%**), low study motivation (**25.5%**), finances (**20.7%**), and teaching arrangements (**18.1%**).
- **Preparatory courses (`n = 5,666`, unweighted):** Not a main route into higher education; entrance-exam prep is the most common share (e.g., **15.9%** University vs. **7.6%** AMK for the current programme), while immigrant prep training is a tiny slice (**0.6%** AMK, **0.2%** University).
- **Internships (in progress):** Additional charts cover internship pay in Finland and abroad programmes; full takeaways will be added once the internship section is finalized.

---

## 📊 Visualizations

### 1. Finances & Stress by Sector
![Finances and Stress by Sector](chart_finances_and_stress_by_sector.png)

### 2. Internship Pay in Finland
![Finland Internship Pay](chart_finland_internship_pay.png)

### 3. Abroad Internship Programmes
![Abroad Internship Programmes](chart_abroad_internship_programmes.png)

### 4. Preparatory Courses by Sector
![Prep Courses by Sector](chart_prep_courses_by_sector.png)

---

## 📂 Repository Structure

```text
.
├── 01_eurostudent_data_prep.ipynb          # Data cleaning and preparation
├── 02_internships_prep_linkedin.ipynb      # Internships, abroad programmes, and prep courses
├── 03_finances_and_study_load.ipynb        # Stress, financial difficulty, and study obstacles
├── chart_abroad_internship_programmes.png  # Chart: internships abroad
├── chart_finances_and_stress_by_sector.png # Chart: University vs. AMK stress & finances
├── chart_finland_internship_pay.png        # Chart: paid vs. unpaid internships in Finland
├── chart_prep_courses_by_sector.png        # Chart: preparatory courses by sector
└── README.md                               # Project documentation
```

---

## 👩‍💻 Author

**Oksana Kocherzhat**  
Data Analyst (OAMK)  
📍 Finland  
🔗 LinkedIn: https://www.linkedin.com/in/oksana-kocherzhat-834518231
