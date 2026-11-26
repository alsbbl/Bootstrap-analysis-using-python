# Bootstrap Analysis Using Python

## Overview

This project explores the application of Bootstrap resampling techniques for statistical analysis using Python.

Bootstrap is a non-parametric statistical method that uses repeated random sampling with replacement from an observed dataset to estimate the sampling distribution of a statistic.

The main objective of this project is to understand how Bootstrap can be applied to statistical estimation, assess sampling variability, and construct confidence intervals without relying entirely on traditional theoretical distribution assumptions.

This project was developed as part of a Machine Learning coursework assignment.

## Objectives

- Understand the fundamental concept of Bootstrap resampling.
- Implement Bootstrap techniques using Python.
- Generate repeated samples with replacement.
- Estimate statistical parameters from resampled datasets.
- Examine the sampling distribution of statistical estimators.
- Analyze the variability and uncertainty of statistical estimates.
- Interpret Bootstrap results through numerical summaries and visualizations.

## Methodology

The analysis follows these stages:

### 1. Data Preparation
- Import the required Python libraries.
- Load and inspect the dataset.
- Identify relevant variables for statistical analysis.
- Prepare the data for resampling.

### 2. Bootstrap Resampling

Generate multiple bootstrap samples by randomly selecting observations with replacement from the original dataset.

Each bootstrap sample maintains the same sample size as the original dataset.

### 3. Statistical Estimation

Calculate the selected statistical estimator for each bootstrap sample.

The resulting estimates are collected to form an empirical sampling distribution.

### 4. Confidence Interval Estimation

Use the distribution of bootstrap estimates to estimate confidence intervals.

The percentile method can be expressed as:

\[
CI_{95\%} =
[Q_{0.025}, Q_{0.975}]
\]

where the quantiles represent the lower and upper bounds of the bootstrap distribution.

### 5. Visualization and Interpretation

Analyze the resulting bootstrap distribution using statistical summaries and graphical representations.

The analysis focuses on understanding:
- Distribution of bootstrap estimates.
- Variability between resamples.
- Confidence interval boundaries.
- Reliability of statistical estimates.

## Statistical Concepts

The project explores the following concepts:

| Concept | Description |
|---|---|
| Bootstrap Resampling | Repeated sampling with replacement |
| Sampling Distribution | Distribution of estimates across bootstrap samples |
| Statistical Estimation | Estimating population parameters |
| Confidence Interval | Quantifying uncertainty around an estimate |
| Sampling Variability | Measuring variation across repeated samples |

## Tools & Technologies

- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy

## Repository Structure

```text
Machine-Learning/
│
├── Tugas Machine Learning_Bootstrap_Safira K. Salsabila_2304010001.ipynb
│
└── README.md
```

## Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/alsbbl/Machine-Learning.git
```

### 2. Navigate to the Project Directory

```bash
cd Machine-Learning
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scipy
```

### 4. Run the Notebook

```bash
jupyter notebook
```

Open the notebook:

`Tugas Machine Learning_Bootstrap_Safira K. Salsabila_2304010001.ipynb`

Alternatively, upload the notebook to Google Colab.

## Project Information

| Information | Details |
|---|---|
| Author | Safira Khoirulanisa Salsabila |
| Student ID | 2304010001 |
| Course | Machine Learning |
| Project Topic | Bootstrap Analysis |
| Programming Language | Python |
| Environment | Google Colab / Jupyter Notebook |

## Conclusion

This project demonstrates the implementation of Bootstrap resampling as a statistical technique for estimating sampling distributions and quantifying uncertainty.

Through repeated sampling with replacement, Bootstrap provides an empirical approach to statistical inference and confidence interval estimation.

The project also highlights the importance of computational statistical methods in supporting data analysis and machine learning workflows.

---

**Keywords:** Bootstrap, Resampling, Statistical Inference, Confidence Interval, Sampling Distribution, Python, Machine Learning, Statistical Computing.
