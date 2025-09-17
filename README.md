# Movie Recommendation System (MovieLens 100K Dataset)

## Project Overview

This project implements a **user-based collaborative filtering recommendation system** using the **MovieLens 100K dataset**. The goal is to recommend movies to users based on similarity of preferences derived from a user-item rating matrix.

---

## Task Description

**Task: Movie Recommendation System (Internship at Ellevo Pathways)**

* **Dataset:** MovieLens 100K (Kaggle)
* **Objective:** Recommend top-rated unseen movies using user similarity
* **Approach:**

  * Construct a user-item matrix
  * Apply Cosine Similarity to compute user similarity
  * Generate recommendations based on weighted ratings
  * Perform a simple evaluation using top-N recommendations
* **Outcome:** Working user-based collaborative filtering system with basic evaluation.

---

## Files in Repository

* `ml-100k/` → dataset folder
* `Movie_Recommendation.ipynb` → Jupyter Notebook implementation
* `README.md` → Project description

---

## Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## Results

* Generated personalized recommendations for users.
* Example: For User 1, recommended movies included *Star Wars (1977)*, *Return of the Jedi (1983)*, and *The Silence of the Lambs (1991)*.
* Visualized most popular movies in the dataset.

---

## Limitations & Future Work

* Current system faces the **cold-start problem** and is limited to collaborative filtering.
* Future improvements: Matrix Factorization (SVD), Hybrid Models, and Deep Learning approaches.

---

## Author

**Tooba**
Internship Task at Ellevo Pathways
