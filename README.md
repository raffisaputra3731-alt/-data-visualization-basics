# Data Visualization Basics

A beginner-level Python data visualization project exploring the capabilities of Matplotlib and Seaborn using the built-in Tips dataset.

## Project Overview

This project focuses on developing fundamental data visualization skills using Python. It demonstrates how to create, customize, and compare different types of visualizations using two popular Python libraries: Matplotlib and Seaborn.

The analysis uses the Tips dataset provided by Seaborn, which contains information about restaurant bills, tips, customers, and dining patterns.

## Project Objectives

- Understand the fundamentals of data visualization using Python.
- Explore and summarize the Tips dataset using Pandas.
- Create different types of charts using Matplotlib and Seaborn.
- Compare the syntax and visualization capabilities of both libraries.
- Customize charts with appropriate titles, labels, colors, and formatting.
- Export visualizations into PNG format.

## Dataset

**Dataset:** Tips Dataset

**Source:** Built-in Seaborn dataset (`sns.load_dataset("tips")`).

The dataset contains restaurant tipping information with the following variables:

| Variable | Description |
|---|---|
| total_bill | Total restaurant bill |
| tip | Tip amount |
| sex | Gender of the customer |
| smoker | Whether the customer is a smoker |
| day | Day of the week |
| time | Lunch or dinner |
| size | Number of people in the dining party |

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Project Implementation

This project implements five types of visualizations using both Matplotlib and Seaborn.

| Visualization | Description |
|---|---|
| Histogram | Distribution of total restaurant bills |
| Bar Chart | Average total bill across different days |
| Box Plot | Distribution of restaurant bills by day |
| Scatter Plot | Relationship between total bills and tips |
| Correlation Heatmap | Correlations among numerical variables |

Each visualization includes customized titles, axis labels, font sizes, and color palettes.

## Repository Structure

```text
data-visualization-basics/
│
├── README.md
├── Data_Visualization_Basics.ipynb
│
└── outputs/
    └── visualization_output.png
```

## How to Run

1. Clone or download this repository.
2. Open the `.ipynb` notebook using Google Colab.
3. Run all cells sequentially.
4. Explore the generated visualizations and interpretations.

## Project Output

The notebook contains the complete Python implementation, generated charts, and brief interpretations of the visualizations.

## Key Learning Outcomes

Through this project, I developed practical skills in:

- Data exploration and preprocessing.
- Creating statistical visualizations.
- Using Matplotlib and Seaborn.
- Customizing charts for better readability.
- Comparing different Python visualization libraries.
- Exporting data visualization outputs.

## Project Reference

This project is part of the roadmap.sh Data Visualization Tutorial:

https://roadmap.sh/projects/data-visualization-tutorial

---

**Project Category:** Data Visualization

**Difficulty:** Beginner

**Author:** Raffi Saputra
