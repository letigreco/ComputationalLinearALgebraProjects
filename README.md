# Computational Linear Algebra Projects

Collection of assignments developed for the **Computational Linear Algebra** course at Politecnico di Torino.

The repository contains three projects covering Principal Component Analysis and clustering, the PageRank algorithm, and a custom implementation of the Singular Value Decomposition.

## Repository Structure

```text
computational-linear-algebra-projects/
├── README.md
│
├── pca and clustering/
│   ├── pca_clustering.ipynb
│   ├── columns_hw.csv
│   └── responses_hw.csv
│
├── pagerank/
│   ├── PageRankAlgorithm_Greco.ipynb
│   ├── Page_Rank_homework_Greco.pdf
│   └── hollins.dat
│
└── svd implementation/
    ├── SVDimplementation_Greco.ipynb
    └── dataset.csv
```

## Projects

### PCA and Clustering

Analysis based on Principal Component Analysis and clustering techniques.

The notebook includes:

- data loading and preprocessing;
- dimensionality reduction using PCA;
- analysis of explained variance;
- visualization of the principal components;
- clustering in the reduced-dimensional space.

Files:

- `pca and clustering/pca_clustering.ipynb`
- `pca and clustering/columns_hw.csv`
- `pca and clustering/responses_hw.csv`

### PageRank Algorithm

Implementation and analysis of the PageRank algorithm using linear algebra and graph theory.

The project includes:

- construction of link and Google matrices;
- computation of PageRank using the power method;
- treatment of dangling nodes;
- sparse matrix representation;
- validation through eigenvalue decomposition and NetworkX;
- application to a directed web graph;
- theoretical exercises on stochastic matrices, eigenvectors and convergence.

Files:

- `pagerank/PageRankAlgorithm_Greco.ipynb`
- `pagerank/Page_Rank_homework_Greco.pdf`
- `pagerank/hollins.dat`

### Singular Value Decomposition

Custom implementation of the Singular Value Decomposition algorithm.

The notebook includes:

- matrix bidiagonalization using Householder reflections;
- QR factorization with column pivoting;
- numerical reconstruction and validation of the SVD;
- comparison between the custom SVD implementation and `sklearn.decomposition.PCA`.

Files:

- `svd implementation/SVDimplementation_Greco.ipynb`
- `svd implementation/dataset.csv`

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

## Running the Projects

Clone or download the repository and start Jupyter Notebook from the main project directory:

```bash
jupyter notebook
```

Open the notebook corresponding to the desired project and run the cells in order.

The data files must remain in the same folders as their corresponding notebooks unless the file paths inside the notebooks are updated.

## Author

Letizia Greco  
Politecnico di Torino
