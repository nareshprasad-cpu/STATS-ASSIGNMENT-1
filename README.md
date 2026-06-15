# STATS-ASSIGNMENT-1
# Exploratory Data Analysis of the Raisin Dataset

## Course Information

**Course:** MBAV 443M – Statistical Modeling and AI-Driven Analytics
**Assignment:** Assignment 1 – Exploratory Data Analysis
**Dataset:** Raisin Dataset (UCI Machine Learning Repository)

---

## Project Overview

This project performs an Exploratory Data Analysis (EDA) on the Raisin Dataset obtained from the UCI Machine Learning Repository. The objective of the analysis is to understand the structure and quality of the dataset, examine variable distributions, identify outliers, explore relationships among variables, and derive meaningful insights from the data.

The dataset contains morphological measurements of two raisin varieties:

* Kecimen
* Besni

A total of 900 observations and 8 variables are included in the dataset.

---

## Repository Structure

```text
.
├── report.pdf
├── notebook.ipynb
├── dataset.csv
└── README.md
```

---

## Dataset Description

The dataset consists of the following variables:

| Variable        | Description                        |
| --------------- | ---------------------------------- |
| Area            | Area of the raisin                 |
| MajorAxisLength | Length of the major axis           |
| MinorAxisLength | Length of the minor axis           |
| Eccentricity    | Shape characteristic of the raisin |
| ConvexArea      | Convex hull area                   |
| Extent          | Ratio of area to bounding box area |
| Perimeter       | Boundary length of the raisin      |
| Class           | Raisin variety (Kecimen or Besni)  |

---

## Tools and Libraries Used

The analysis was performed using Python and the following libraries:

* Pandas
* NumPy
* Matplotlib
* Seaborn
* UCI ML Repository (ucimlrepo)

---

## Analysis Performed

The following exploratory data analysis tasks were completed:

* Dataset overview and structure assessment
* Data type verification
* Missing value analysis
* Duplicate record detection
* Descriptive statistical analysis
* Distribution analysis using histograms
* Outlier detection using boxplots
* Class distribution analysis
* Correlation analysis using a heatmap
* Relationship exploration using scatterplots

---

## Key Findings

* The dataset contains 900 observations and 8 variables.
* No missing values were identified.
* No duplicate records were found.
* The dataset is balanced with 450 observations each for Kecimen and Besni raisins.
* Several size-related variables exhibit positive skewness.
* Outliers are present in variables such as Area, ConvexArea, and Perimeter.
* Strong positive correlations exist among Area, ConvexArea, MajorAxisLength, and Perimeter.

---

## Conclusion

The Raisin Dataset is clean, balanced, and suitable for exploratory analysis and future predictive modelling tasks. The analysis revealed meaningful relationships among morphological features and highlighted the potential of these variables for distinguishing between raisin varieties.

---

## Academic Integrity Statement

This analysis was completed independently as part of the MBAV 443M course requirements. Generative AI tools were used for coding guidance and interpretation support. All outputs were reviewed, validated, and understood before submission.
