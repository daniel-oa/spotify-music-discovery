# Spotify Music Discovery Using Unsupervised Learning

## Overview

This project explores patterns and similarities among Spotify tracks using unsupervised machine learning.

Using a dataset of 114,000 Spotify tracks, I applied different clustering algorithms and dimensionality reduction techniques to investigate how tracks can be grouped based on their audio features, without using genre labels during model training.

The resulting clusters were examined using Spotify's genre labels to understand how similarities in audio features relate to genre categories.

## Objectives

- Explore patterns and similarities among Spotify tracks using audio features.
- Apply different unsupervised clustering algorithms.
- Investigate dimensionality reduction techniques and their effect on clustering.
- Examine the relationship between discovered clusters and Spotify's genre labels.
- Compare the results and limitations of the different approaches.

## Dataset

The dataset was obtained from Kaggle and contains **114,000 Spotify tracks** and 21 columns, including track metadata, popularity, and audio features.

**Source:** [Spotify Tracks Dataset – Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)

For this project, I selected 12 numerical audio features:

- Danceability
- Energy
- Key
- Loudness
- Mode
- Speechiness
- Acousticness
- Instrumentalness
- Liveness
- Valence
- Tempo
- Time Signature

The `track_genre` column was excluded from model training and retained for interpreting the resulting clusters.

### Dataset Setup

The dataset is not included in this repository. To run the notebook:

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset).
2. Extract the downloaded files.
3. Create an `archive` folder in the repository's root directory.
4. Place `dataset.csv` inside the `archive` folder.

The expected file structure is:

```text
spotify-music-discovery/
│
├── archive/
│   └── dataset.csv
│
├── spotify_music_discovery.ipynb
├── README.md
└── .gitignore
```

The notebook loads the dataset using the following relative path:

`archive/dataset.csv`

## Methodology

### 1. Data Preparation

- Selected 12 numerical audio features.
- Standardised the features using `StandardScaler`.
- Retained genre labels separately for post-clustering interpretation.

### 2. Clustering Algorithms

Four clustering algorithms were explored:

- **K-Means:** Used the Elbow Method to guide the selection of 10 clusters.
- **DBSCAN:** Explored density-based clustering and the identification of noise points.
- **Agglomerative Clustering:** Applied hierarchical clustering using Ward linkage.
- **Mean Shift:** Investigated clustering based on regions of high data-point density.

### 3. Dimensionality Reduction

Four dimensionality reduction techniques were explored:

- **Principal Component Analysis (PCA):** Reduced the original 12 features to 9 components while retaining 92.29% of the total variance.
- **Kernel PCA:** Applied an RBF kernel to explore nonlinear relationships in the audio features.
- **Multidimensional Scaling (MDS):** Projected the sampled tracks into two dimensions while attempting to preserve pairwise distances.
- **Non-negative Matrix Factorization (NMF):** Decomposed the non-negative audio feature matrix into 9 components.

K-Means was subsequently applied to the PCA, Kernel PCA, and NMF representations to examine the resulting cluster structures.

## Key Findings

- K-Means produced recognisable genre concentrations, including clusters with high proportions of comedy, sleep, classical, ambient, and techno tracks.
- PCA retained much of the structure identified by the original K-Means model while reducing the feature space.
- DBSCAN and Mean Shift produced uneven cluster distributions, with Mean Shift particularly dominated by one large cluster.
- Agglomerative Clustering identified some highly concentrated genre groups, although several clusters contained diverse genres.
- Kernel PCA and NMF did not demonstrate a clear improvement in genre separation.
- The MDS projection showed a dense central distribution with scattered outliers, rather than clearly separated groups.

Overall, the results suggest that similarities in Spotify audio features do not always correspond directly to Spotify's genre classifications.

## Limitations

- Some algorithms were evaluated using a 5,000-track sample, while others used the full dataset.
- Results from the full dataset and sampled data are therefore not directly comparable in every case.
- Spotify genre labels represent predefined categories and do not necessarily reflect all similarities captured by audio features.
- The MDS visualisation was limited to two dimensions, which may not fully represent the structure of the original feature space.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/daniel-oa/spotify-music-discovery.git
   ```

2. Navigate to the project directory:

   ```bash
   cd spotify-music-discovery
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

4. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) and follow the Dataset Setup instructions above.

5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `spotify_music_discovery.ipynb` and run the notebook cells.

