# 🧭 TripAdvisor NLP Recommendation System

**Author:** Othman Bouchentouf  
**Program:** DIA2  
**Course:** Information Retrieval & NLP  

---

## 📌 Overview

This project implements a **text-based recommendation system** for TripAdvisor places (hotels, restaurants, and attractions).

Given the reviews of a place, the system recommends **similar places based solely on textual data**, without using metadata during training or inference.

> Core idea: *Similar experiences are described using similar language.*

---

## 🎯 Objectives

- Build a recommendation system using **only user reviews**
- Compare two retrieval models:
  - TF-IDF + Cosine Similarity
  - BM25
- Evaluate performance at:
  - Coarse level (place type)
  - Fine-grained level (subcategory, cuisine, etc.)

---

## 📂 Dataset

### 1. Reviews Dataset (`reviews83325.csv`)
- ~340,000 TripAdvisor reviews
- Fields:
  - `idplace`
  - `review`
  - `titre`
  - `note`
  - `langue`
  - `date`

### 2. Places Dataset (`tripadvisor.csv`)
- 3,761 places
- Metadata:
  - `typeR`
  - `priceRange`
  - `restaurantType`
  - `restaurantTypeCuisine`
  - `activiteSubCategorie`
  - `activiteSubType`

### 3. Lookup Tables
- Map IDs to labels:
  - cuisines
  - restaurant types
  - attraction categories

---

## 🔄 Pipeline

### 1. Preprocessing
- Merge title + review
- Lowercase text
- Remove non-alphabetic characters
- Normalize whitespace

### 2. Filtering
- Keep only English reviews (`langue == 'en'`)
- Result: **153,062 reviews**

### 3. Size Normalization (Top-N)
- Keep top 20 reviews per place (sorted by rating)
- Remove places with < 3 reviews

Final dataset:
- 1,294 places
  - 647 training
  - 647 testing

### 4. Vectorization

#### TF-IDF
- Max features: 20,000
- Remove rare words (`min_df=2`)
- Remove frequent words (`max_df=0.9`)
- Use unigrams + bigrams
- Sublinear TF scaling
- Similarity: cosine similarity

#### BM25
- Parameters:
  - k1 = 1.5
  - b = 0.75
- Probabilistic ranking model
- Outputs relevance scores directly

### 5. Ranking
- Rank all candidate places for each query
- Return most similar ones

---

## 📏 Evaluation

### Metric: Ranking Error
- Position of the first correct result
- 0 = perfect match

### Level 1 (Coarse)
- Match based on:
  - `typeR` (Hotel, Restaurant, Attraction)

### Level 2 (Fine-Grained)

| Type        | Matching Condition |
|------------|------------------|
| Hotel      | Same priceRange |
| Restaurant | Shared cuisine or type |
| Attraction | Shared subcategory or subtype |

⚠️ Metadata is used **only for evaluation**, not for training.

---

## 📊 Results

### Level 1 (Coarse)

| Model  | Mean Error | Perfect Matches |
|--------|-----------|----------------|
| TF-IDF | 0.491     | 88.9%          |
| BM25   | 0.496     | 86.2%          |

- Both models >97% accuracy in Top-5

---

### Level 2 (Fine-Grained)

| Model  | Mean Error | Perfect Matches |
|--------|-----------|----------------|
| TF-IDF | 5.021     | 75.1%          |
| BM25   | 8.168     | 70.3%          |

---

## 🧠 Key Insights

- TF-IDF outperforms BM25 overall
- Strong performance at coarse level due to domain-specific vocabulary
- BM25 underperforms in fine-grained tasks due to term saturation
- Repeated keywords (e.g., "sushi", "museum") are critical for accuracy

---

## ⚠️ Limitations

- Bias toward highly-rated reviews (Top-N strategy)
- Removes many places with few reviews
- No semantic understanding (e.g., "tasty" ≠ "delicious")

---

## 🚀 Future Improvements

- Apply **LSA (Truncated SVD)** for latent semantics
- Use **Sentence-BERT embeddings**
- Improve review selection (diversity instead of rating)
- Explore hybrid models (TF-IDF + embeddings)

---

## ✅ Conclusion

This project demonstrates that a **review-only NLP system** can effectively recommend similar places.

- 88.9% accuracy at type level
- 75.1% accuracy at subcategory level

TF-IDF proves to be a strong and reliable baseline for text-based recommendation systems.

---
