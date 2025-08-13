# Python Fundamentals Capstone Project

## 📌 Project Overview
This project is a **Python Fundamentals Capstone** assignment that demonstrates data manipulation, cleaning, and processing using **Pandas** and **NumPy**.  
It involves working with **three CSV files** (`employee.csv`, `seniority_level.csv`, `project.csv`) and performing **10 sequential tasks** to transform and analyze the data.

The goal of this project is to evaluate Python skills for real-world data handling scenarios.

---

## 📂 Dataset Description

### 1. `employee.csv`
| Column  | Description |
|---------|-------------|
| ID      | Unique employee ID |
| Name    | Employee full name |
| Gender  | M = Male, F = Female |
| City    | Project city location |
| Age     | Number of years the project will be active |

### 2. `seniority_level.csv`
| Column  | Description |
|---------|-------------|
| ID      | Employee ID |
| Designation Level | 1 = highest, 4 = lowest (above 4 = ineligible) |

### 3. `project.csv`
| Column  | Description |
|---------|-------------|
| ID      | Employee ID |
| Project | Project name |
| Cost    | Project cost (may have missing values) |
| Status  | Finished / Ongoing / Failed |

---

## 🛠 Tasks Completed

1. **Create and Save CSVs**  
   Generated `employee.csv`, `seniority_level.csv`, and `project.csv` from given data.

2. **Handle Missing Project Costs**  
   Filled missing values using a **running average** (via a `for` loop).

3. **Split Names**  
   Split `Name` into `First Name` and `Last Name`, removed old column.

4. **Join DataFrames**  
   Merged all three dataframes into a single `Final` dataframe.

5. **Calculate Bonus**  
   Added a 5% bonus for employees with **Finished** projects.

6. **Demotion & Removal**  
   Demoted designation level by 1 for employees with **Failed** projects.  
   Removed employees with designation level above 4.

7. **Add Prefix**  
   Added `Mr.` / `Mrs.` to `First Name`, dropped `Gender`.

8. **Promotion**  
   Promoted employees with `Age > 29` by 1 level.

9. **Total Project Cost**  
   Created `TotalProjCost.csv` summarizing total project cost per employee.

10. **Filter by City**  
    Displayed employees whose city contains the letter `"o"`.

---

## 📦 Files in this Repository
