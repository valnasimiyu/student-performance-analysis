# Student Performance Analysis

A data analysis of student scores in Mathematics, English and Science using **Python, Pandas and Matplotlib**, done in a Jupyter Notebook.

## What the notebook does
- Loads and explores the dataset (`head`, `tail`, `info`, `describe`)
- Cleans the `Gender` column (`M`/`F` to `Male`/`Female`)
- Creates `Total_Marks` and `Average_Marks` columns
- Filters students with an average of 65 or more
- Groups by gender and compares mean, max and min average marks
- Visualizes results with a bar chart, histogram, box plot and study-hours/average-marks scatter plot

## Key results
| Metric | Value |
|---|---|
| Mean average mark | 67.26 |
| Highest average mark | 88.0 |
| Lowest average mark | 48.0 |

The full write-up (objectives, method, findings, conclusion) is in the final cell of the notebook.

## Project structure
```
.
├── notebooks/student_performance_analysis.ipynb
├── data/                 # place student_scores.csv here (see data/README.md)
├── requirements.txt
└── README.md
```

## Getting started
```bash
git clone <your-repo-url>
cd student-performance-analysis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/student_performance_analysis.ipynb
```

## Dataset
Expected columns: `StudentID, Name, Gender, Math_Score, English_Score, Science_Score, Study_Hours_Per_Day`. See `data/README.md`.
