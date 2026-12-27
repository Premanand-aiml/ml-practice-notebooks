# Machine Learning Practice Notebooks

Scikit-learn practice notebooks covering regression, classification, clustering, and dimensionality reduction, with a mix of clean minimal examples and full case-study walkthroughs.

## Notebook index

### Regression
| Notebook | Topic |
|---|---|
| `Housing Price_Linear Regression.ipynb` | Linear regression on housing data with pandas and sklearn |
| `New Housing_Linear regression.ipynb` | Train/test split, `LinearRegression`, MSE and R² evaluation |
| `Linear regression with sklearn.ipynb` | Minimal linear regression example with scikit-learn |
| `Linear Regression without sklearn.ipynb` | Linear regression implemented from scratch with NumPy |

### Classification
| Notebook | Topic |
|---|---|
| `telecom-churn-prediction-logistic-regression.ipynb` | Telecom customer churn case study using logistic regression (`statsmodels` and scikit-learn) |
| `Handwritten-Digit-MNIST-SVM.ipynb` | Handwritten digit classification with an SVM classifier |
| `Iris Example 1.ipynb` | Exploratory data analysis on the Iris dataset |

### Clustering
| Notebook | Topic |
|---|---|
| `K Means Clustering.ipynb` | K-means clustering basics |
| `K Means Algo.ipynb` | Step-by-step k-means walkthrough with scaling and evaluation |
| `AgglomerativeClustering.ipynb` | Agglomerative clustering on Iris with a dendrogram |
| `Hierachical Agglomerative.ipynb` | Hierarchical agglomerative clustering example |
| `Divisive Clustering.ipynb` | Divisive clustering demonstration |

### Dimensionality reduction
| Notebook | Topic |
|---|---|
| `PCA-Housing.ipynb` | Principal Component Analysis on housing data |
| `PCA_Wine dataset.ipynb` | PCA on the scikit-learn Wine dataset |

## Running the notebooks

Use Jupyter Notebook/JupyterLab or Google Colab:

```bash
pip install jupyter
jupyter notebook
```

Main libraries: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, and `statsmodels`.

- Most datasets load directly from scikit-learn or seaborn; if a notebook references a local CSV/dataset path, point it at your own copy of the data.
- Many notebooks include saved plots and outputs from earlier runs.

## License

No license is currently specified for these practice notebooks.
