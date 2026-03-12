# 📊 Aspect-Based Sentiment Analysis 

## 📖 Project Overview

This project implements **Aspect-Based Sentiment Analysis (ABSA)** to analyze sentiments and extract meaningful aspects from the book *Mind Platter* by Najwa Zebian.

Unlike traditional sentiment analysis that evaluates sentiment at the document or sentence level, **ABSA focuses on identifying specific aspects within the text and determining the sentiment associated with each aspect**. This approach provides deeper insights into the emotions and themes expressed throughout the book.

The system combines **Natural Language Processing (NLP)** techniques such as preprocessing, aspect extraction, and sentiment classification with a **machine learning model** to analyze textual sentiment patterns across chapters.

---

# 📚 Dataset

* **Source:** *Mind Platter* by Najwa Zebian
* **Content:** Text extracted from **15 chapters** of the book
* **Format:** Structured as a **Pandas DataFrame**

| Column | Description                         |
| ------ | ----------------------------------- |
| Title  | Chapter title                       |
| Text   | Full textual content of the chapter |

---

# ⚙️ Methodology

The workflow of the project is divided into four main stages:

## 1️⃣ Text Preprocessing

To prepare the text for analysis, several preprocessing steps were applied:

* Tokenization of sentences into words
* Removal of punctuation, abbreviations, and stopwords
* Conversion of text to lowercase
* Formatting tokens for consistent processing

These steps help reduce noise and improve the quality of extracted features.

---

## 2️⃣ Aspect Extraction

Key aspects are extracted using linguistic and syntactic analysis techniques:

* **Part-of-Speech (POS) Tagging**
  Identifies grammatical roles of words such as nouns, verbs, and adjectives.

* **Dependency Parsing**
  Determines grammatical relationships between words in a sentence.

* **Pattern-Based Extraction**
  Uses patterns such as:

  * Adjective + Noun
  * Verb + Adverb

These patterns help identify important aspects discussed in the text.

---

## 3️⃣ Sentiment Analysis

Sentiment polarity for each extracted aspect is determined using **VADER (Valence Aware Dictionary and Sentiment Reasoner)**.

The model categorizes sentiments into:

* **Positive**
* **Negative**
* **Neutral**

Sentiment scores are calculated using VADER’s **compound polarity score**.

---

## 4️⃣ Machine Learning Model

### Multinomial Naïve Bayes (MNB)

A **Multinomial Naïve Bayes classifier** was implemented to classify sentiments.

Key steps include:

* **Feature Extraction:** TF-IDF Vectorization
* **Training/Test Split:** 80% training, 20% testing
* **Classification:** Sentiment prediction for extracted aspects

---

# 🚀 Key Features

### 🔹 Aspect-Level Sentiment Analysis

* Extracts specific aspects from the text
* Assigns sentiment polarity to each aspect
* Provides detailed sentiment insights

### 🔹 Chapter-Level Sentiment Evaluation

* Aggregates sentiment scores for entire chapters
* Identifies overall sentiment trends across the book

### 🔹 Performance Evaluation

* Evaluates model accuracy on both **granular (aspect-level)** and **holistic (chapter-level)** analysis.

---

# 📈 Results

| Analysis Type       | Accuracy  |
| ------------------- | --------- |
| Individual Chapters | **84%**   |
| Entire Chapters     | **66.7%** |

### Key Observations

* Sentiment classification performs better when chapters are analyzed individually.
* Aspect-level analysis provides more detailed emotional insights compared to whole chapter analysis.
* The model effectively identifies positive, negative, and neutral sentiments associated with extracted aspects.

---

# 🛠️ Installation

### Requirements

Ensure you have **Python 3.x** installed along with the following libraries:

* Pandas
* Scikit-learn
* SpaCy
* NLTK
* VADER Sentiment Analysis

Install dependencies using:

```bash
pip install -r requirements.txt

```

---

# 🔬 Technologies Used

* **Python**
* **Natural Language Processing**
* **SpaCy**
* **NLTK**
* **VADER Sentiment Analysis**
* **Scikit-learn**
* **TF-IDF Vectorization**
* **Multinomial Naïve Bayes**

---



