# Movie Genre Classifier

This project implements a **Movie Genre Classification** model using machine learning.  
It predicts the genre of movies based on features such as title, overview, keywords, and other metadata.


---

## Problem Statement

The goal is to build a model that can classify movies into one or more genres based on their textual and categorical features.  
This is a **multi-class classification problem** where each movie belongs to one primary genre.

---

## Dataset

- **Source**: Kaggle Movies Dataset  
- **Files Used**:  
  - `kaggle_movie_train.csv` → for training  
  - `kaggle_movie_test.csv` → for testing  

**Columns include:**
- `id` → Unique movie ID  
- `title` → Movie title  
- `overview` → Short description of the movie  
- `keywords` → Important keywords related to the movie  
- `genres` → Target variable (labels)

---

## Approach

1. **Data Preprocessing**  
   - Handle missing values  
   - Text cleaning (stopword removal, lemmatization)  
   - Feature extraction using TF-IDF  

2. **Model Building**  
   - Tried multiple models:  
     - Logistic Regression  
     - Naive Bayes  
     - Random Forest  
     - Support Vector Machine (SVM)  
   - Selected the best-performing model based on accuracy & F1-score  

3. **Evaluation**  
   - Accuracy, Precision, Recall, F1-score  
   - Confusion Matrix  

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/movie-genre-classifier.git
cd movie-genre-classifier
