# Analysis of Game Popularity and User Engagement on Steam Platform

## 📌 Project Overview
This repository contains an in-depth data analysis of the digital gaming industry using a real-world Steam store dataset. The project explores the core factors driving game popularity, user engagement patterns, pricing strategies, and industry evolution—specifically highlighting market shifts like the independent (Indie) developer boom post-2015.

This project was developed as part of the M.Tech Data Science & Analytics curriculum under the guidance of **Dr. Karan Bajaj** at the **School of Computing and AI, Lovely Professional University**.

---

## 🛠️ Tech Stack & Libraries
The analysis was performed entirely within a **Jupyter Notebook** environment using **Python**:
* **Pandas**: Data manipulation, cleaning, and structural formatting.
* **NumPy**: High-performance numerical computations.
* **Matplotlib & Seaborn**: Statistical data visualizations (heatmaps, scatter plots, histograms).
* **Datetime**: Feature engineering for time-series extraction.

---

## 📊 Dataset Profile
* **Source:** Real-world Steam store catalog data sourced from [Kaggle](https://www.kaggle.com/datasets/nikdavis/steam-store-games).
* **Attributes Analyzed:** Game titles, genres, release dates, pricing information, platform compatibility, user review counts, positive rating ratios, and average playtime statistics.

---

## ⚙️ Data Preprocessing Workflow
Before building visualizations, raw data was cleaned to ensure statistical accuracy:
1.  **Missing Value Treatment:** Checked null entries via `.isnull().sum()`. Dropped or imputed numerical columns (like price) using statistical medians, and tagged missing categorical fields as `"Unknown"`.
2.  **Duplicate Removal:** Dropped redundant rows using `.duplicated()` to eliminate data bias.
3.  **Data Type Correction:** Converted mixed formats into explicit types using `.astype()` (e.g., parsing dates into proper `datetime` objects, cleaning strings to numbers).
4.  **Feature Engineering:** * Extracted `Release Year` and `Month` from raw timeline data.
    * Segmented continuous prices into operational brackets: *Free-to-Play, Low, Medium, High*.
5.  **Outlier Auditing:** Applied box plots to isolate viral anomalies (e.g., massive multiplayer titles with extreme playtime) from computational errors.

---

## 📈 Key Insights & Analytical Results

### 1. Game Release Trends
* A massive exponential spike in game releases occurred **after 2015**, heavily driven by accessible digital distribution tools and independent (Indie) studios.
* Monthly heatmaps reveal clear **seasonal release peaks** strategized around Steam’s global seasonal holiday sales.

### 2. Genre Dominance
* **Action, Indie, and Adventure** control the vast majority of catalog volume. 
* While Indie games have the highest release frequency, they remain highly price-competitive. Using the `.explode()` function allowed the split of multi-genre tagged entries for exact mapping.

### 3. Price vs. Popularity
* The majority of retail games settle under a competitive price bracket ($30–$60). 
* **Free-to-play models** act as a major pipeline for user acquisition. Statistically, higher pricing does *not* correlate with higher user satisfaction scores.

### 4. User Engagement & Playtime
* A strong correlation exists between positive rating ratios and global user traction.
* **Playtime Analysis** shows a weak correlation with a game's price tag. Long-term player retention depends entirely on core gameplay loop quality rather than retail value.

### 5. Platform Infrastructure
* **Windows absolutely dominates** the ecosystem, demonstrating strict platform dependency during development. Mac and Linux compliance remains highly restricted across the catalog.

---

## 🚀 Future Scope
* **Live Stream API Integration:** Transitioning from static CSV pipelines to dynamic, real-time data streaming.
* **Natural Language Processing (NLP):** Incorporating sentiment analysis models on text-based user reviews to extract qualitative player feedback.
* **Machine Learning Recommendation Engine
