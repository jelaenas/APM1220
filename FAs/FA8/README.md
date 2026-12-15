# **Formative Assessment 8: Cluster Analysis**
This repository contains a reproducible  cluster analysis of the UCI Wholesale Customers dataset. The notebook applies hierarchical clustering (Ward and Complete linkage), K-means, and Gaussian mixture model clustering to the six annual spending variables.

## **Dataset**
The dataset is taken from UCI Machine Learning Repository — Wholesale Customers (https://archive.ics.uci.edu/dataset/292/wholesale+customers), with the notebook
directly downloading it using ucimlrepo (fetch_ucirepo(id=292)). Alternatively, the CSV file for the dataset can also be found in this repository. Channel and Region are used only for supplementary cluster profiling and are not included in distance calculations.

## **Reproduce the analysis**
1. Clone or download this repository.
2. Install the packages listed above.
3. Open APM1220_FA8_Completed.ipynb in Jupyter Notebook, JupyterLab, or Google Colab.
4. Run all cells from top to bottom while connected to the internet so the notebook can retrieve the dataset from UCI.

## **Reproducibility notes**
- Random seed: 1220.
- Cluster labels are arbitrary identifiers, not pre-existing customer categories.
