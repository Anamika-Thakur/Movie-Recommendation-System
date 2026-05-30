# 🎬 Hybrid Movie Recommendation Engine using KNN and Genome Tag Analysis

## Overview

Hybrid Movie Recommendation Engine is a large-scale Machine Learning project that combines **Collaborative Filtering** and **Content-Based Filtering** to generate personalized and explainable movie recommendations.

Built using the **MovieLens Latest Full Dataset (33M Ratings)**, the system leverages user behavior, movie metadata, genome relevance scores, and user-generated tags to recommend movies that are both similar in content and preferred by similar audiences.

Unlike traditional recommendation systems that rely solely on user ratings, this project integrates **Genome Tag Analysis**, enabling deeper understanding of movie themes and improving recommendation quality through a hybrid approach.

---

## Project Goals

* Build a scalable movie recommendation system using K-Nearest Neighbors (KNN).
* Recommend movies based on both user preferences and movie content.
* Utilize genome relevance scores to understand hidden movie characteristics.
* Generate explainable recommendations using semantic movie tags.
* Demonstrate real-world recommendation system design and evaluation techniques.

---

## Dataset

Dataset Used:

**MovieLens Latest Full Dataset**

* Approximately 33 million ratings
* 2 million tag applications
* 86,000+ movies
* 330,000+ users
* 14 million genome relevance scores
* 1,100 genome tags

Dataset Link:

https://grouplens.org/datasets/movielens/latest/

Files Used:

| File              | Purpose                 |
| ----------------- | ----------------------- |
| movies.csv        | Movie metadata          |
| ratings.csv       | User ratings            |
| tags.csv          | User-generated tags     |
| genome-tags.csv   | Genome tag definitions  |
| genome-scores.csv | Genome relevance scores |

---

## How the System Works

The recommendation engine follows a complete end-to-end Machine Learning pipeline:

```text
MovieLens Dataset
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
Collaborative Filtering (Ratings)
        ↓
Content-Based Filtering (Genome Scores)
        ↓
Hybrid Recommendation Engine
        ↓
Recommendation Explanation System
        ↓
Movie Recommendations
```

---

## Features Used

### Collaborative Features

* User Ratings
* Movie Ratings Matrix
* User Preference Patterns

### Content Features

* Genome Relevance Scores
* Genome Tags
* Movie Metadata
* User-Generated Tags

---

## Exploratory Data Analysis (EDA)

The project includes comprehensive analysis of:

* Rating Distribution
* User Activity Distribution
* Movie Popularity Analysis
* Genre Distribution
* Most Frequently Used Tags
* Genome Tag Relevance Analysis

Key insights include:

* Most ratings fall between 3 and 5 stars.
* User activity is highly skewed, with a small number of power users contributing a large portion of ratings.
* Drama, Comedy, and Action are among the most represented genres.
* Genome scores reveal rich semantic relationships between movies.

---

## Feature Engineering

### Collaborative Filtering Features

A Movie-User interaction matrix is created:

```text
Movies × Users
```

Missing ratings are filled with zeros and converted into a sparse matrix representation for efficient computation.

### Content-Based Features

Genome relevance scores are transformed into:

```text
Movies × 1100 Genome Tags
```

Each movie is represented by a semantic profile containing relevance scores for 1,100 descriptive tags.

Example:

```text
Interstellar

Space Exploration      0.99
Future Society         0.95
Scientific Discovery   0.93
Thought Provoking      0.91
```

---

## Models Used

### 1. Collaborative Filtering KNN

Uses user rating patterns to identify movies liked by similar audiences.

**Algorithm:**

* K-Nearest Neighbors
* Cosine Similarity
* Brute Force Search

Purpose:

```text
Users who liked this movie also liked...
```

---

### 2. Content-Based KNN

Uses genome tag relevance scores to identify movies with similar themes and characteristics.

**Algorithm:**

* K-Nearest Neighbors
* Cosine Similarity
* Genome Feature Space

Purpose:

```text
Movies with similar content and themes
```

---

### 3. Hybrid Recommendation Engine

The final recommendation score combines both approaches:

Hybrid Score:

Collaborative Similarity × 0.6 + Content Similarity × 0.4

This balances:

* User behavior patterns
* Movie content similarity

to produce more robust recommendations.

---

## Recommendation Explainability

The system provides explanations for recommendations using genome tags.

Example:

```text
Recommended Movie: Arrival

Shared Themes:
✓ Space Exploration
✓ Alien Contact
✓ Science Fiction
✓ Thought Provoking
✓ Future Society
```

This improves transparency and user trust.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* SciPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---


## Sample Recommendation Flow

```text
Input:
Interstellar (2014)

Collaborative Filtering:
→ Inception
→ The Prestige
→ The Dark Knight

Content-Based Filtering:
→ Arrival
→ Gravity
→ The Martian

Hybrid Recommendations:
→ Arrival
→ Inception
→ Gravity
→ The Martian
→ The Prestige
```

---

## Key Learning Outcomes

* Recommender Systems
* Collaborative Filtering
* Content-Based Filtering
* Hybrid Recommendation Architectures
* K-Nearest Neighbors (KNN)
* Sparse Matrix Optimization
* Cosine Similarity
* Feature Engineering
* Explainable AI (XAI)
* Large-Scale Data Processing

---


This project demonstrates how a modern recommendation system can combine user behavior and semantic movie understanding to generate high-quality, explainable recommendations. By integrating Collaborative Filtering, Content-Based Filtering, and Genome Tag Analysis, the system moves beyond traditional KNN recommenders and provides a scalable foundation for real-world recommendation applications.
