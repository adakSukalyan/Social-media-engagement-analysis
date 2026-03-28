# 📊 Social Media Engagement Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![EDA](https://img.shields.io/badge/Type-EDA-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs an in-depth exploratory data analysis (EDA) on a large-scale social media engagement dataset to uncover patterns in user interaction, sentiment, and campaign performance.

The analysis focuses on understanding how different factors—such as platform, sentiment, and content—impact engagement metrics like likes, shares, and comments.

---

## 📊 Dataset Information

* **Dataset Size:** ~12,000 records
* **Features:** 28 columns
* **Key Attributes:**

  * Platform (Instagram, Twitter, YouTube, etc.)
  * Engagement metrics (likes, shares, comments)
  * Sentiment (score, label, emotion)
  * Campaign data (name, phase)
  * User behavior metrics

> ⚠️ The dataset file is located inside the `notebook/` folder.

---

## 🎯 Objectives

* Perform data cleaning and preprocessing
* Analyze engagement metrics across platforms
* Identify top-performing posts and campaigns
* Explore sentiment impact on engagement
* Visualize key trends and patterns

---

## 🛠️ Tech Stack

* **Python**
* **Pandas** – data manipulation
* **Matplotlib** – visualization
* **Seaborn** – visualization
* **Jupyter Notebook** – analysis

---

## 📁 Project Structure

```
social-media-analysis/
│── notebook/
│   ├── socialMediaAnalysis.ipynb
│   └── social_media_engagement_dataset.csv
│
│── reports/
│   ├── socialMediaAna.html
│   ├── socialMediaAna.pdf
│
│── screenshots/
│   ├── distribution.png
│   ├── avg_engagement.png
│   ├── top_posts.png
│
│── README.md
│── requirements.txt
│── .gitignore
```

---

## 🔍 Exploratory Data Analysis (EDA)

Key steps performed:

* Data loading and inspection
* Handling missing values
* Feature engineering (`Total_Engagement`)
* Statistical analysis of engagement metrics
* Identification of top-performing posts

---

## 📈 Key Insights

* Likes contribute the largest share of total engagement across posts
* Engagement varies significantly, reflecting diverse audience behavior
* High-performing posts often combine strong sentiment with high impressions
* Campaign timing and platform choice influence engagement outcomes
* User engagement trends differ across platforms and content types

---

## 📊 Visualizations

### 📈 Engagement Distribution

* Histogram analysis of likes, shares, and comments

### 📊 Average Engagement Metrics

* Comparison of mean engagement across metrics

### 🔥 Top Performing Posts

* Visualization of highest engagement posts

---

## 📸 Sample Visualizations

### 📊 Engagement Distribution

<p align="center">
  <img src="screenshots/distribution.png" width="600"/>
</p>

### 📈 Average Engagement Metrics

<p align="center">
  <img src="screenshots/avg_engagement.png" width="600"/>
</p>

### 🔥 Top Performing Posts

<p align="center">
  <img src="screenshots/top_posts.png" width="600"/>
</p>

---

## 🚀 How to Run the Project

### 1. Clone the repository

```
git clone https://github.com/your-username/social-media-analysis.git
cd social-media-analysis
```

### 2. Install dependencies

```
pip install -r requirements.txt
```

Make sure Python (>=3.8) is installed before running the project.

### 3. Run the notebook

```
jupyter notebook
```

---

## 💡 Skills Demonstrated

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Data Visualization
* Feature Engineering
* Insight Generation from Real-world Data

---

## 📌 Use Case

This project demonstrates the ability to analyze large-scale social media data and extract actionable insights that can support:

* Marketing strategy optimization
* Campaign performance evaluation
* Audience behavior analysis

---

## 🚀 Project Outcome

This project showcases a complete data analysis workflow—from raw dataset exploration to insight generation—highlighting practical data science skills applicable to real-world business problems.

---

## 🔮 Future Improvements

* Add interactive dashboard (Streamlit)
* Perform sentiment-based prediction modeling
* Build ML model for engagement prediction
* Add time-series analysis

---

## 👨‍💻 Author

**Sukalyan Adak**

* B.Tech CSE (AI/ML) Student
* Interested in Data Science, Machine Learning & Full Stack Development

---

## ⭐ If you found this project useful

Give it a ⭐ on GitHub!
