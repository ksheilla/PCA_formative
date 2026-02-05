## Principal Component Analysis (PCA) Starting From Scratch.

This project applies Principal Component Analysis (PCA) with the application of NumPy only. The idea is to use non-dimensionality reduction on a set of data, retaining as much variance in the data as possible, converting correlated variables to set of non-correlated principal components that are linearly independent.

## Project Workflow

The steps involved in the implementation are as follows:

## Standardization of the Data: Normalized the data to mean 0 and standard deviation of 1. This makes features with large scales not to take emphasis on the analysis.
## Calculation of Covariance Matrix: Calculated covariance matrix to get an idea of how the features change in respect to one another.
## Eigendecomposition: Computed covariance eigenvalues (measures of size of variance) and covariance eigenvectors (measures of major directions).
## Sorting and Selection: The eigenvectors were sorted in descending order (by their corresponding eigenvalues) and the top $k$ components of the eigenvectors were selected.
## Projection: Projected the original high dimensional data onto the new principal component space.

## Results

The following visualization can be compared to the data prior to the transformation of the data (PCA): 

 ## Prefiltering PCA: The data points are graphically represented in original feature space where correlation can be observed.
 ## Following PCA: The data are rotated and projected on PC1 and PC2. Notice that PC1
