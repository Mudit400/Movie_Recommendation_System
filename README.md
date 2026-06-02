# 🎬 Movie Recommendation System

## 📌 Overview

The Movie Recommendation System is a machine learning-based application that recommends movies similar to a user's selected movie. The system analyzes movie metadata such as genres, keywords, cast, crew, and overview to identify similarities between movies and provide personalized recommendations.

This project demonstrates the application of Natural Language Processing (NLP), feature engineering, and content-based recommendation techniques using Python.

---

## 🚀 Features

* Recommend similar movies based on user selection
* Content-based filtering approach
* Fast recommendation generation using cosine similarity
* Interactive user interface built with Streamlit
* Uses TMDB movie dataset containing 5000+ movies
* Easy to extend with collaborative filtering and hybrid recommendation techniques

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries & Frameworks

* Pandas
* NumPy
* Scikit-learn
* NLTK
* Pickle
* Streamlit

### Machine Learning Concepts

* Natural Language Processing (NLP)
* Feature Extraction
* Text Vectorization
* Cosine Similarity
* Content-Based Recommendation Systems

---

## 📂 Dataset

The project uses the TMDB 5000 Movie Dataset:

* tmdb_5000_movies.csv
* tmdb_5000_credits.csv

Dataset includes:

* Movie title
* Genres
* Keywords
* Cast
* Crew
* Overview
* Popularity metrics

---

## 🔄 Project Workflow

### 1. Data Collection

Load movie and credits datasets.

### 2. Data Preprocessing

* Merge datasets
* Handle missing values
* Select relevant features
* Extract genres, cast, crew, keywords, and overview

### 3. Feature Engineering

Create a combined text feature called "tags" using:

* Genres
* Keywords
* Cast
* Crew
* Overview

### 4. Text Vectorization

Convert textual data into numerical vectors using CountVectorizer.

### 5. Similarity Calculation

Calculate cosine similarity between movies.

### 6. Recommendation Generation

Return top similar movies based on similarity score.

### 7. Deployment

Deploy recommendation engine using Streamlit.

---

## 📁 Project Structure

Movie_Recommendation_System/

├── App.py

├── Recc_system_tmdb.ipynb

├── tmdb_5000_movies.csv

├── tmdb_5000_credits.csv

├── Recommendation_System/

├── README.md

├── requirements.txt

└── .gitignore

---

## ▶️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Movie_Recommendation_System.git
cd Movie_Recommendation_System
```

### Create Virtual Environment

```bash
conda create -n movie_rec python=3.10
conda activate movie_rec
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run App.py
```

The application will open in your browser.

---

## 📊 Recommendation Example

Input:

```text
Avatar
```

Output:

```text
Guardians of the Galaxy
John Carter
Star Trek
The Fifth Element
Aliens
```

---

## 📈 Future Improvements

* Collaborative Filtering
* Hybrid Recommendation System
* Deep Learning-Based Recommendations
* User Authentication
* Movie Poster Integration
* Real-Time TMDB API Integration
* Personalized User Profiles

---

## 🎯 Learning Outcomes

Through this project, the following skills were developed:

* Data Cleaning & Preprocessing
* NLP Techniques
* Feature Engineering
* Machine Learning Pipelines
* Similarity-Based Algorithms
* Streamlit Application Development
* Git & GitHub Version Control

---

## 👨‍💻 Author

Mudit Singh Thakur

Aspiring Data Scientist | Machine Learning Engineer | AI Enthusiast
