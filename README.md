# Unsupervised Learning

This repository contains a Jupyter notebook that explores core unsupervised learning techniques with Python and scikit-learn. The notebook focuses on clustering, image segmentation, semi-supervised label propagation, and density-based clustering.

## Contents

- `notebooks/unsupervised_learning.ipynb` - main notebook with the experiments and visualizations.
- `notebooks/my_ladybug.png` - image used for K-Means color segmentation.
- `datasets/` - placeholder folder for local datasets.
- `models/` - placeholder folder for saved models or experiment outputs.

## Topics Covered

The notebook demonstrates:

- K-Means clustering on synthetic blob data.
- Cluster prediction, distance transforms, and cluster center inspection.
- K-Means initialization with `k-means++` and the Elkan algorithm.
- Mini-Batch K-Means for faster clustering.
- Silhouette score evaluation.
- Image segmentation by clustering RGB pixel values.
- Using clustering to choose representative handwritten digits.
- Label propagation from representative samples to a larger training set.
- DBSCAN clustering on two-moons data.
- Using K-Nearest Neighbors to classify new samples based on DBSCAN core points.

## Requirements

Install the main Python packages used by the notebook:

```bash
pip install numpy scikit-learn matplotlib pillow jupyter
```

The notebook was created with Python 3.12, but it should work with recent Python 3 versions supported by scikit-learn.

## How to Run

1. Clone or download the repository.
2. Install the dependencies:

```bash
pip install numpy scikit-learn matplotlib pillow jupyter
```

3. Start Jupyter:

```bash
jupyter notebook
```

4. Open:

```text
notebooks/unsupervised_learning.ipynb
```

5. Run the cells from top to bottom.

## Notes

- The notebook uses generated datasets from scikit-learn such as `make_blobs`, `load_digits`, and `make_moons`.
- The ladybug image is already included in `notebooks/my_ladybug.png`, so the image segmentation section can run locally without downloading it again.
- Some outputs depend on random initialization, but most experiments use fixed `random_state` values for reproducibility.
