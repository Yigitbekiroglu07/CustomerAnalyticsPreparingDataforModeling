# Customer Analytics: Preparing Data for Modeling

## Project Overview

This project focuses on preparing and optimizing a customer dataset for machine learning by improving data types, reducing memory usage, and filtering records based on specific business criteria using Python and Pandas.

The project is based on a real-world scenario involving **Training Data Ltd.**, a large online data science education provider. The main objective is to prepare anonymized student data that can eventually be used to predict whether students are looking for a new job, helping connect potential candidates with recruiters.

## Objectives

- Explore and understand the structure of the dataset.
- Perform exploratory data analysis (EDA) on categorical variables.
- Identify nominal, ordinal, and binary categorical features.
- Optimize numerical data types to reduce memory consumption.
- Convert categorical variables into appropriate Pandas data types.
- Represent binary variables using Boolean values.
- Apply filtering criteria to extract relevant student records.
- Prepare a more memory-efficient dataset for future machine learning applications.

## Dataset Description

The project uses the `customer_train.csv` dataset, containing anonymized information about students enrolled in online training programs.

**Dataset size:** 19,158 rows and 14 columns.

| Feature | Description |
|---|---|
| `student_id` | Unique identifier assigned to each student. |
| `city` | Encoded identifier of the student's city. |
| `city_development_index` | Scaled development index of the student's city. |
| `gender` | Student's gender. |
| `relevant_experience` | Indicates whether the student has relevant work experience. |
| `enrolled_university` | Type of university course enrollment, if applicable. |
| `education_level` | Student's highest education level. |
| `major_discipline` | Student's field of study. |
| `experience` | Total years of work experience. |
| `company_size` | Number of employees at the student's current employer. |
| `company_type` | Type of the student's current employer. |
| `last_new_job` | Number of years between the current and previous jobs. |
| `training_hours` | Total number of completed training hours. |
| `job_change` | Indicates whether the student is looking for a new job (1 = Yes, 0 = No). |

## Technologies and Libraries

- **Python** – Main programming language.
- **Pandas** – Data manipulation, analysis, and data type optimization.
- **Jupyter Notebook** – Interactive development and analysis environment.

## Project Workflow

### 1. Data Loading and Exploration

- Import the Pandas library.
- Load the dataset from `customer_train.csv`.
- Examine the first rows using `head()`.
- Explore categorical variables and their frequency distributions using `value_counts()`.
- Identify the existing data types and missing values.

### 2. DataFrame Duplication

Create a separate copy of the original DataFrame (`ds_jobs_transformed`) to perform data type transformations without modifying the original dataset.

### 3. Data Type Optimization

Different columns are converted into more appropriate and memory-efficient data types.

**Numerical Features:**

| Column | Original / Target Type |
|---|---|
| `student_id` | int64 → int32 |
| `training_hours` | int64 → int32 |
| `city_development_index` | float64 → float16 |

**Binary Features:**

The following columns are converted into Boolean values:

- `relevant_experience`
  - No relevant experience → False
  - Has relevant experience → True
- `job_change`
  - 0 → False
  - 1 → True

**Ordinal Categorical Features:**

Ordered categorical data types are assigned to the following columns:

- `enrolled_university`
- `education_level`
- `experience`
- `company_size`
- `last_new_job`

Explicit category ordering is defined to preserve the natural order of these variables.

**Nominal Categorical Features:**

The remaining categorical columns are converted into Pandas `category` data types to reduce memory consumption.

### 4. Data Filtering

The transformed dataset is filtered according to two business criteria:

- Students must have at least 10 years of work experience.
- Students must work at companies with at least 1,000 employees.

These conditions are applied using Boolean indexing.

## Results

The data type optimization significantly reduces memory consumption.

Based on the original dataset and the transformations implemented in the notebook:

| Metric | Original Dataset | Optimized Dataset |
|---|---:|---:|
| Number of Rows | 19,158 | 19,158 |
| Number of Columns | 14 | 14 |
| Memory Usage | ~10.51 MB | ~0.40 MB |

**Memory Reduction:** Approximately 96.2%.

After applying the filtering conditions, the resulting dataset contains **2,201 student records**.

*Note: The memory comparison above measures data type optimization before filtering. The filtered dataset is smaller due to the reduction in the number of records.*

## Project Structure

```text
CustomerAnalyticsPreparingDataforModeling/
│
├── customer_train.csv    # Original student dataset
├── notebook.ipynb        # Data exploration and preprocessing
├── hr-image-small.png    # Project image
└── README.md             # Project documentation
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CustomerAnalyticsPreparingDataforModeling.git
```

### 2. Navigate to the Project Directory

```bash
cd CustomerAnalyticsPreparingDataforModeling
```

### 3. Install Dependencies

```bash
pip install pandas jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebook.ipynb` and execute the cells to explore the dataset and perform the data preprocessing steps.

## Key Learnings

Through this project, I practiced:

- Exploratory Data Analysis (EDA).
- Data type optimization with Pandas.
- Memory-efficient data manipulation.
- Numerical and categorical data conversion.
- Ordinal and nominal feature identification.
- Boolean encoding of binary variables.
- DataFrame filtering and indexing.
- Preparing datasets for machine learning workflows.

## Future Improvements

- Implement more comprehensive missing value handling.
- Explore additional feature engineering techniques.
- Perform further data quality checks.
- Prepare the processed dataset for machine learning model development.

---

**Project Focus:** Data Preprocessing | Exploratory Data Analysis | Pandas | Memory Optimization | Machine Learning Preparation
