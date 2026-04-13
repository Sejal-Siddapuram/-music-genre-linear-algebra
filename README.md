# 🎵 Music Genre Pattern Detection using Linear Algebra

This project applies core **Linear Algebra concepts** to analyze music data and detect patterns across different genres — without using any machine learning models.

The goal is to demonstrate that **genre clustering can be achieved purely through matrix operations**.

---

## 📌 Problem Statement

Music files can be converted into numerical features such as tempo, energy, spectral centroid, MFCC coefficients, etc. These features form a matrix representation of songs.

This project builds a complete pipeline that:

* Converts song data into a matrix
* Removes redundant features
* Identifies dominant acoustic patterns
* Projects songs into lower-dimensional space
* Visualizes genre-based clustering

---

## 📂 Dataset

We use the **GTZAN Genre Dataset** from Kaggle.

🔗 Download link:
https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification

📁 Required file:
features_30_sec.csv

⚠️ Important:
Place this file in the **same directory as `mini.py`**
OR update this line in the code:

```python
DATASET_PATH = "features_30_sec.csv"
```

---

## ⚙️ How to Run

1. Clone the repository:

```bash
git clone <your-repo-link>
cd <your-repo-name>
```

2. Install dependencies:

```bash
pip install numpy pandas matplotlib
```

3. Ensure dataset file is present:

```
features_30_sec.csv
```

4. Run the script:

```bash
python mini.py
```

---

## 🧠 Linear Algebra Pipeline

The project follows a structured 9-step pipeline:

1. **Matrix Representation**
   Songs are converted into a matrix (rows = songs, columns = features)

2. **RREF / Rank Calculation**
   Determines how many features are linearly independent

3. **Vector Spaces (Row, Column, Null Space)**
   Understands structure and dimensionality of the data

4. **Linear Independence & Basis Selection**
   Removes redundant features

5. **Gram-Schmidt Orthogonalization**
   Converts basis into orthogonal feature directions

6. **Projection onto Subspace**
   Reduces noise and improves representation

7. **Least Squares Approximation**
   Estimates missing or dependent feature values

8. **Eigenvalues & Eigenvectors**
   Identifies dominant acoustic patterns

9. **Diagonalization (Dimensionality Reduction)**
   Reduces data to 2D for visualization

---

## 📊 Output

The final output is a **2D genre cluster visualization**:

* Each point represents a song
* Colors represent different genres
* Songs of the same genre form clusters

Generated file:

```
genre_pattern_detection.png
```

---

## 📁 Project Structure

```
.
├── mini.py
├── README.md
└── features_30_sec.csv   (download separately)
```

---

## 🛠️ Tech Stack

* Python 3
* NumPy
* Pandas
* Matplotlib

---



## 💡 Key Insight

This project shows that complex pattern recognition tasks like music genre classification can be achieved using **pure linear algebra techniques**, without relying on machine learning models.
