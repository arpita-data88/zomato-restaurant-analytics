# 🍕 Zomato Restaurant Analytics — Bengaluru

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?logo=numpy)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> Exploratory data analysis on 20 Bengaluru restaurants using Python, Pandas, and NumPy.  
> Built as part of my Executive PG in Data Science & AI — Week 2 project.

---

## 📊 Key Insights

| # | Insight |
|---|---------|
| 1 | Malleshwaram tops Bengaluru with 4.80 avg rating-CTR's legendary dosa pulling it ahead of Indiranagar and Koramangala |
| 2 | Restaurants **without** online ordering rated slightly higher on average (4.45 vs 4.27) |
| 3 | Best value duo: Brahmin's Coffee Bar (₹80, 4.6⭐) and MTR (₹200, 4.9⭐) — both Budget price, both iconic |
| 4 | South Indian cuisine dominates with the most restaurants and consistently high ratings |

---

## 🛠️ Tech Stack

- **Python 3.10**
- **Pandas** — groupby, filtering, pd.cut, agg
- **NumPy** — vectorised scoring, log1p
- **Matplotlib** — bar chart + pie chart

---

## 📁 Project Structure

```
zomato-restaurant-analytics/
│
├── zomato_analysis.ipynb   # Main Colab notebook
├── zomato_analysis.png     # Output chart
└── README.md
```

---

## 🔍 Analysis Performed

1. **Data creation** — realistic Bengaluru restaurant dataset (20 restaurants)
2. **Feature engineering** — price range buckets using `pd.cut`, popularity score using NumPy
3. **Business questions answered:**
   - Which area has the highest average rating?
   - Does online ordering correlate with higher ratings?
   - Top 5 most popular restaurants by custom score
   - Best value restaurants (high rating + budget price)
   - Cuisine-wise performance summary

---

## 📈 Output

![Zomato Analysis Chart](zomato_analytics.png)

---

## 👩‍💻 About

Built by **Arpita Smruti Subhalaxmi**  
Executive PG — Data Science & AI  
📍 Bengaluru, India

[![LinkedIn](https://www.linkedin.com/in/arpita-smruti-subhalaxmi-a77b88s55/)
