# Principal Component Analysis (PCA) from Scratch

This project implements **Principal Component Analysis (PCA)** using only **NumPy**. The goal is to reduce the dimensionality of a dataset while preserving as much variance as possible, transforming correlated features into a set of linearly uncorrelated principal components.

##  Project Workflow

The implementation follows these core mathematical steps:

1.  **Data Standardization**: Scaled the data to have a mean of 0 and a standard deviation of 1. This ensures that features with larger scales do not dominate the analysis.
2.  **Covariance Matrix Calculation**: Computed the covariance matrix to understand how the features vary in relation to each other.
3.  **Eigendecomposition**: Calculated the **eigenvalues** (representing variance magnitude) and **eigenvectors** (representing principal directions) of the covariance matrix.
4.  **Sorting & Selection**: Sorted the eigenvectors by their corresponding eigenvalues in descending order and selected the top $k$ components.
5.  **Projection**: Projected the original high-dimensional data onto the new principal component space.

##  Results

The visualization below compares the data before and after the PCA transformation. 



* **Before PCA**: Data points are plotted in their original feature space where correlations are visible.
* **After PCA**: Data is rotated and projected onto PC1 and PC2. Notice that **PC1** captures the maximum variance (spread) of the data.

##  Requirements

* Python 3.x
* NumPy
* Matplotlib (for visualization)

##  How to Use
1. Clone the repository.
2. Ensure your dataset is in a NumPy array format.
3. Run the notebook/script to see the dimensionality reduction in action.
