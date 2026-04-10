# 🎬 Movie Recommendation System

## 📌 Overview

This project is a **Content-Based Movie Recommendation System** built using Machine Learning techniques.
It recommends movies similar to a given movie based on textual features like genres, overview, and tagline.

The system also includes a **hybrid recommendation approach**, combining similarity with movie ratings to provide better quality suggestions.

---

## 🚀 Features

* Content-based filtering using **TF-IDF**
* Movie similarity using **Cosine Similarity**
* Hybrid recommendation (Similarity + Ratings)
* Fast recommendations using preprocessed data
* Clean and scalable ML pipeline

---

## 🧠 Technologies Used

* Python 🐍
* Pandas
* NumPy
* Scikit-learn
* NLTK

---

## 📊 Dataset

* TMDB Movies Dataset
* ~45,000 movies
* Features used:

  * Genres
  * Overview
  * Tagline
  * Vote Average
  * Popularity

---

## ⚙️ Methodology

1. Data Cleaning & Preprocessing
2. Feature Engineering (Combining text features into `tags`)
3. Text Processing (Lowercasing, stopword removal, lemmatization)
4. TF-IDF Vectorization
5. Cosine Similarity Computation
6. Recommendation Generation

---

## 🔥 Recommendation Functions

### 🔹 1. Similar Movies

Returns movies similar to the input movie:

```python
recommend("Avatar")
```

---

### 🔹 2. Best Recommended Movies

Returns high-quality similar movies using hybrid ranking:

```python
recommendBestMovie("Avatar")
```

---

## 📁 Project Files

| File                              | Description       |
| --------------------------------- | ----------------- |
| `MovieRecommendationSystem.ipynb` | Main notebook     |
| `movies.pkl`                      | Processed dataset |
| `vectors.pkl`                     | TF-IDF vectors    |
| `tfidf.pkl`                       | Vectorizer model  |

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone <your-repo-link>
cd movie-recommendation-system
```

2. Install dependencies

```bash
pip install pandas numpy scikit-learn nltk
```

3. Run the notebook or load pickle files

---

## 📈 Evaluation

Since this is a recommendation system, traditional accuracy is not applicable.
The model is evaluated using:

* Precision@K
* Recall@K
* Qualitative analysis of recommendations

---

## ⚠️ Limitations

* No user-based personalization
* Depends on text quality
* Cannot capture user preferences

---

## 🔮 Future Work

* Add collaborative filtering
* Use deep learning models
* Build a web interface (FastAPI + React)
* Deploy as a full-stack application

---

## 📚 References

* Scikit-learn Documentation
* Kaggle TMDB Dataset
* Machine Learning Resources

---

## 👨‍💻 Author

**SHREEANSH SAHU**

---

## ⭐ If you like this project, give it a star!
