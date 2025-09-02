#  Sentiment Analysis on IMDB Reviews

##  Problem
We want to classify IMDB movie reviews into **positive** or **negative** using NLP and Machine Learning.

---

##  Objectives
1. Clean and preprocess text data (lowercase, remove symbols, stopwords, lemmatization).  
2. Convert text to numbers using **TF-IDF**.  
3. Train models: **Logistic Regression** and **SVM**.  
4. Evaluate with **accuracy, precision, recall, F1-score**.  
5. Visualize results with **word clouds, confusion matrix, sentiment distribution**.  

---

## Dataset
The dataset is too large to upload here.  
 Please download it from Kaggle:  
[IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

---

## Steps

### 🔹 Task 1: Preprocessing
- Lowercase text  
- Remove punctuation, numbers, and special characters  
- Tokenization  
- Stopword removal  
- Lemmatization  

### 🔹 Task 2: Feature Extraction
- Convert text into numbers using **TF-IDF (max 5000 features)**  

### 🔹 Task 3: Model Training
- Split dataset (80% train, 20% test)  
- Train **Logistic Regression** and **SVM**  

### 🔹 Task 4: Evaluation
- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix  

### 🔹 Task 5: Visualization
- Word Cloud of **positive reviews**  
- Word Cloud of **negative reviews**  
- Sentiment Distribution bar chart  

---

## Results
| Model                | Accuracy | Precision | Recall | F1-score |
|-----------------------|----------|-----------|--------|----------|
| Logistic Regression   |  XX%     |  XX%      |  XX%   |  XX%     |
| SVM                   |  XX%     |  XX%      |  XX%   |  XX%     |

*(Fill in your actual results after running the code)*

---

##  Sample Outputs
-  Confusion Matrix  
-  Word Clouds  
-  Sentiment Distribution  

---

##  How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/Sentiment-Analysis.git
   cd Sentiment-Analysis
