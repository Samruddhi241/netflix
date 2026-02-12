📌 Netflix Data Cleaning Project
📖 Project Overview

This project focuses on cleaning the Netflix dataset to prepare it for further analysis and visualization. The dataset contained missing values, unnecessary columns, and inconsistent data that needed preprocessing before performing any analysis.

🎯 Objective

To clean the Netflix dataset by:

Removing irrelevant columns

Handling missing values

Ensuring data consistency

Preparing the dataset for analysis

🛠 Tools & Technologies Used

Python

Pandas

Git & GitHub

🧹 Data Cleaning Steps Performed
1️⃣ Loaded the Dataset

Imported the dataset using Pandas.

Used proper encoding (latin1) to avoid decoding errors.

2️⃣ Removed Unnecessary Columns

Dropped all Unnamed columns that contained 100% null values.

3️⃣ Handled Missing Values

Missing values were treated as follows:

director → Replaced with "Not Available"

cast → Replaced with "Not Available"

country → Filled using most frequent value (mode)

date_added → Filled using most frequent value (mode)

rating → Filled using most frequent value (mode)

duration → Filled using most frequent value (mode)

4️⃣ Removed Duplicate Records

Checked and removed duplicate rows to ensure data integrity.

📊 Dataset Information

Total Records: 8809

Dataset cleaned and ready for further analysis.

No missing values remain after cleaning.

📁 Project Structure
Netflix-Data-Cleaning/
│
├── netflix_titles.csv
├── cleaned_netflix.csv
├── cleaning.py / cleaning.ipynb
└── README.md

✅ Outcome

The dataset is now:

Free from missing values

Free from unnecessary columns

Clean and structured

Ready for EDA, visualization, or machine learning tasks