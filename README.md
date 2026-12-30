<div align="center">

# 🧩 HobbyMatch

**A hybrid ML recommendation engine that matches people by their tastes**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
</p>

</div>

---

## 📌 Overview

**HobbyMatch** is a web app that computes a **0–100% compatibility score** between users from what they like and dislike.

Users pick their favourites across **six categories**: 🎬 movies, 📺 series, 🎵 songs, 📚 books, 🎨 hobbies and 🕷️ phobias. A **hybrid recommendation engine** then combines **10 different similarity and machine-learning methods** into a single weighted match score.

> The catalogue includes **600+ hobbies** and **300+ phobias**, each with an image.

---

## 🧠 The Matching Engine

The core of the project is `GelismisHibritEslesmeMotoru` (*Advanced Hybrid Matching Engine*) in [`esleme_algoritma.py`](esleme_algoritma.py).

Each user is turned into a preference vector, plus demographic features. The engine scores every other user with ten methods and blends the results:

| # | Method | Family | Weight |
|---|---|---|---|
| 1 | Jaccard similarity | Set overlap | **0.25** |
| 2 | Collaborative cosine similarity | Collaborative filtering | 0.12 |
| 3 | Normalized vector cosine | Vector similarity | 0.10 |
| 4 | NMF factorization | Matrix factorization | 0.10 |
| 5 | K-Means clustering | Clustering | 0.10 |
| 6 | Collaborative Pearson correlation | Collaborative filtering | 0.08 |
| 7 | k-Nearest Neighbors | Neighbourhood | 0.07 |
| 8 | Euclidean distance | Vector similarity | 0.06 |
| 9 | Truncated SVD | Matrix factorization | 0.06 |
| 10 | DBSCAN clustering | Density clustering | 0.06 |

A **category-similarity bonus** is added on top. It rewards users who share preferences inside the same category. Repeated queries are served from a similarity cache.

```text
User selections ──► Preference vectors + demographic features
                          │
     ┌──────────┬─────────┼──────────┬───────────┐
     ▼          ▼         ▼          ▼           ▼
 Similarity  Collab.   NMF/SVD   K-Means/    k-NN
 (Jaccard,   filtering            DBSCAN
 cosine, L2) (cos/Pearson)
     └──────────┴─────────┼──────────┴───────────┘
                          ▼
           Weighted blend + category bonus
                          ▼
                Match score  0 – 100 %
```

---

## ✨ Features

- 🔐 **Sign-up with email verification**: a code is sent over Gmail SMTP, then the user sets a password
- 🗂️ **Six preference categories** with image-rich selection pages
- 🎵 **In-app song preview**
- 📊 **Ranked match results** with percentage scores
- ⚙️ **Environment-based config**: no credentials in the code

---

## 🗂️ Project Structure

```text
├── main.py               # Flask app: auth, category pages, matching routes
├── esleme_algoritma.py   # Hybrid ML matching engine
├── database.sql          # MySQL schema + demo data
├── templates/            # Jinja2 pages (sign-up, categories, results)
├── static/
│   ├── hobiler/          # 600+ hobby images
│   ├── fobiler/          # 300+ phobia images
│   ├── kitaplar/         # book covers
│   └── sarkilar/         # song previews
├── requirements.txt
└── .env.example
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/Banihzn/Hobilere_gore_eslestirme_sitesi.git
cd Hobilere_gore_eslestirme_sitesi

pip install -r requirements.txt

# Import the schema and demo data
mysql -u root -p your_database < database.sql

# Configure DB and SMTP credentials
cp .env.example .env

python main.py   # → http://127.0.0.1:5000
```

> ℹ️ All users and data in `database.sql` are **synthetic**. They exist only to demonstrate the matching results.

---

## 👥 Team

Developed as a team project.

| Contributor | GitHub |
|---|---|
| Ali Said Şaşmaz | [@Alisasmaz1](https://github.com/Alisasmaz1) |
| Bani Haznevi | [@Banihzn](https://github.com/Banihzn) |
