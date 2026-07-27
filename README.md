# Computational Linear Algebra Coursework

Collection of numerical assignments developed for the **Computational Linear Algebra** course at Politecnico di Torino.

The repository contains three Jupyter Notebook projects covering Principal Component Analysis, the PageRank algorithm, and a custom implementation of the Singular Value Decomposition.

## Repository Structure

```text
computational-linear-algebra-coursework/
├── README.md
│
├── pca/
│   └── HWpca2526_Greco.ipynb
│
├── pagerank/
│   ├── PageRankAlgorithm_Greco.ipynb
│   └── Page_Rank_homework_Greco.pdf
│
└── svd/
    ├── SVDimplementation_Greco.ipynb
    └── SVDimplementation_Greco.pdf
```

## Assignments

### Principal Component Analysis

The PCA notebook explores dimensionality reduction through Principal Component Analysis, including data preprocessing, covariance-based analysis, principal components, and explained variance.

File:

- `pca/HWpca2526_Greco.ipynb`

### PageRank Algorithm

Implementation and analysis of the PageRank algorithm using linear algebra and graph theory.

The assignment includes:

- construction of link and Google matrices;
- computation of PageRank using the power method;
- treatment of dangling nodes;
- sparse matrix representation;
- validation using eigenvalue decomposition and NetworkX;
- application to a large directed web graph;
- theoretical exercises on stochastic matrices, eigenvectors, connectivity, and convergence.

Files:

- `pagerank/PageRankAlgorithm_Greco.ipynb`
- `pagerank/Page_Rank_homework_Greco.pdf`

### Singular Value Decomposition

Custom implementation of a Singular Value Decomposition algorithm.

The assignment includes:

- matrix bidiagonalization using Householder reflections;
- QR factorization with column pivoting;
- reconstruction and numerical validation of the SVD;
- comparison between the custom SVD implementation and `sklearn.decomposition.PCA`.

Files:

- `svd/SVDimplementation_Greco.ipynb`
- `svd/SVDimplementation_Greco.pdf`

## Data

The datasets used in the assignments are not included in this repository.

To reproduce the analyses, place the required files in the corresponding assignment folder and verify the paths used in the data-loading cells of each notebook.

Some notebooks were developed using datasets distributed as part of the course material and may therefore not run completely without the original input files.

## Requirements

- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Matplotlib
- NetworkX
- Scikit-learn

The main dependencies can be installed with:

```bash
pip install numpy pandas scipy matplotlib networkx scikit-learn jupyter
```

## Running the Notebooks

Clone or download the repository and start Jupyter Notebook from the project directory:

```bash
jupyter notebook
```

Then open the desired notebook and run its cells in order.

## Author

Letizia Greco  
Politecnico di Torino
