# Outlier Detection in Data Science

This repository demonstrates how to detect outliers in a dataset using two common statistical methods: **IQR (Interquartile Range)** and **Z-score**. The project uses a credit card dataset (`creditCard.csv`) as an example and provides clear visualizations to identify anomalies.

## Features

- Detect outliers using the **IQR method** with:
  - Boxplots
  - Scatter plots
- Detect outliers using the **Z-score method** with:
  - Scatter plots
- Practical example using a credit card transactions dataset.

## Dataset

The notebook uses `creditCard.csv`, which contains anonymized credit card transaction data. Ensure your CSV file is in the same directory as the notebook to run it seamlessly.

## Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/ShahKrishi/Outliers.git
   ```

2. Open the Jupyter notebook:

   ```bash
   jupyter notebook Outliers.ipynb
   ```
3. Follow the steps in the notebook to explore outlier detection using IQR and Z-score methods.

## Installation

Make sure you have the following Python packages installed:

* pandas
* numpy
* matplotlib
* seaborn
* scipy

You can install them using pip:

```bash
pip install pandas numpy matplotlib seaborn scipy
```

## Visualizations

* **Boxplots**: Show the spread of data and highlight outliers.
* **Scatter plots**: Visualize the distribution and detect anomalies.
* **Z-score scatter**: Identify points that deviate significantly from the mean.
