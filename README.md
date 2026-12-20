<h1 align="center">🍽️ Zomato Restaurant Data Analysis</h1>

<p align="center">
  <b>Exploratory Data Analysis (EDA) to understand restaurant types, customer ratings, pricing and online-ordering behaviour on Zomato.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Seaborn-Visualization-4c72b0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Status">
</p>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Demo Video](#-demo-video)
3. [Business Problem & Objectives](#-business-problem--objectives)
4. [Dataset](#-dataset)
5. [Tech Stack](#-tech-stack)
6. [Methodology](#-methodology)
7. [Key Findings (with Visuals)](#-key-findings-with-visuals)
8. [Business Recommendations](#-business-recommendations)
9. [Limitations](#-limitations)
10. [Future Scope](#-future-scope)
11. [Repository Structure](#-repository-structure)
12. [How to Run](#-how-to-run)
13. [Author](#-author)

---

## 📌 Project Overview

Zomato is one of India's largest food-discovery and delivery platforms. Restaurant listings carry signals such as **type of service, rating, votes, price and online-ordering availability**, and these signals decide where a platform should invest in offers, partnerships and onboarding.

This project performs an end-to-end exploratory analysis on a Zomato restaurant dataset to answer six practical business questions: *which restaurant types dominate, which attract the most engagement, how restaurants are rated, what couples typically spend, whether online ordering is linked to better ratings, and where offline-heavy segments could be converted with targeted offers.*

**Workflow:** Raw data → Cleaning → EDA → Visualisation → Insights → Recommendations

---

## 🎥 Demo Video

> 📺 **Walkthrough of the project, code and insights:**
>
> **[▶ Watch the demo on YouTube / Drive](ADD_YOUR_VIDEO_LINK_HERE)**

<!-- Optional: clickable thumbnail
[![Watch the demo](images/video_thumbnail.png)](ADD_YOUR_VIDEO_LINK_HERE)
-->

---

## 🎯 Business Problem & Objectives

| # | Business Question | Analysis Used |
|---|-------------------|---------------|
| 1 | Which type of restaurant is most common on the platform? | Count plot |
| 2 | Which restaurant type receives the most votes (engagement)? | Aggregation + line plot |
| 3 | What rating range do most restaurants fall in? | Histogram |
| 4 | What do couples typically spend (cost for two)? | Count plot |
| 5 | Do restaurants with online ordering get better ratings? | Box plot + mean overlay |
| 6 | Which restaurant types are offline-heavy (offer opportunity)? | Pivot table + heatmap |

---

## 📂 Dataset

- **File:** [`data/Zomato_dataset.csv`](data/Zomato_dataset.csv)
- **Size:** 148 restaurants × 7 columns
- **Missing values:** None

| Column | Type | Description |
|--------|------|-------------|
| `name` | string | Restaurant name |
| `online_order` | Yes / No | Whether the restaurant accepts online orders |
| `book_table` | Yes / No | Whether table booking is available |
| `rate` | string → float | Rating, stored as text like `4.1/5` (cleaned to `4.1`) |
| `votes` | int | Number of customer votes (proxy for engagement) |
| `approx_cost(for two people)` | int | Approximate cost for two people (₹) |
| `listed_in(type)` | category | Restaurant category: Dining, Cafes, Buffet, other |

**Quick profile**

| Metric | Value |
|--------|-------|
| Average rating | 3.63 / 5 (range 2.6 – 4.6) |
| Average cost for two | ₹418 (median ₹400, range ₹100 – ₹950) |
| Restaurants accepting online orders | 58 of 148 (39%) |
| Restaurants with table booking | 8 of 148 (5%) |

---

## 🛠 Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## 🔬 Methodology

1. **Data loading:** read the CSV with Pandas.
2. **Initial exploration:** `head()`, `info()`, `describe()` to check structure, data types and nulls.
3. **Data cleaning:** the `rate` column was stored as text (`"4.1/5"`). A custom function (`handleRate`) split the string and converted it to a numeric `float`. No null values were found afterwards.
4. **Exploratory analysis:** six business questions answered with grouping, pivoting and visualisation.
5. **Insight generation:** findings converted into business-facing conclusions.

```python
def handleRate(value):
    value = str(value).split('/')[0]
    return float(value)

df['rate'] = df['rate'].apply(handleRate)
```

---

## 📊 Key Findings (with Visuals)

### 1️⃣ Dining is the dominant restaurant type
Of 148 restaurants, **110 (74%) are Dining**, followed by Cafes (23), other (8) and Buffet (7).

![Restaurant type distribution](images/01_restaurant_type_distribution.png)

---

### 2️⃣ Dining attracts the most votes overall
Dining collects **20,363 votes (about 52% of all votes)**, followed by other (9,367), Cafes (6,434) and Buffet (3,028).

> 💡 **Analyst note:** Dining leads on *total* votes mainly because it has the most restaurants. On an *average-per-restaurant* basis, Buffet (~433) and Cafes (~280) out-engage Dining (~185), and the small "other" group is highest (~1,171, likely driven by a few very popular outlets).

![Votes by restaurant type](images/02_votes_by_restaurant_type.png)

---

### 3️⃣ Most restaurants are rated 3.8 – 4.2
The largest rating bucket is **3.8–4.2 (51 restaurants)**. The average is 3.63, so ratings are generally healthy, with few restaurants below 3.0.

![Rating distribution](images/03_rating_distribution.png)

---

### 4️⃣ Couples most commonly spend about ₹300 for two
The most frequent price point is **₹300 (23 restaurants)**; the median is ₹400. Very high-end places (₹900+) are rare, with only 3 restaurants.

![Cost for two distribution](images/04_cost_for_two_distribution.png)

---

### 5️⃣ Online-ordering restaurants are rated higher
| Online ordering | Avg. rating | Median rating | Restaurants |
|-----------------|-------------|---------------|-------------|
| Yes | **3.86** | 3.9 | 58 |
| No | 3.49 | 3.4 | 90 |

Restaurants offering online ordering score about **0.37 points higher** on average.

![Online order vs rating](images/05_online_order_vs_rating.png)

---

### 6️⃣ Dining is offline-heavy; Cafes lean online
| Type | Online | Offline | % Online |
|------|--------|---------|----------|
| Dining | 33 | 77 | 30% |
| Cafes | 15 | 8 | 65% |
| Buffet | 4 | 3 | 57% |
| Other | 6 | 2 | 75% |

![Type vs online order heatmap](images/06_type_vs_online_order_heatmap.png)

**Conclusion:** Customers appear to prefer in-person experiences at Dining restaurants, while Cafes (and the small "other" group) lean towards online ordering.

---

## 💼 Business Recommendations

1. **Run offline/dine-in offers for Dining restaurants.** 70% of them do not take online orders, and dine-in is where their demand sits.
2. **Convert offline Dining restaurants to online ordering selectively.** 77 Dining restaurants are offline-only, a large onboarding opportunity, and online-enabled restaurants tend to be rated higher (see caveat below).
3. **Double down on Cafes for delivery campaigns.** Cafes have the highest online adoption among the main categories.
4. **Anchor promotions around the ₹300–₹400 price band for couples,** the most common spend range.
5. **Promote high-engagement Buffet and Cafe outlets,** which get more votes per restaurant than Dining.

---

## ⚠️ Limitations

Reading these honestly matters for any real-world use of the results:

- **Small sample:** 148 restaurants. Findings are indicative, not statistically conclusive.
- **Restaurant-level, not order-level:** the data describes *restaurants*, not individual customer orders. Statements like "customers prefer X" are inferred from restaurant listings, not from actual order behaviour.
- **Correlation ≠ causation:** online-ordering restaurants have higher ratings, but this does not prove online ordering *causes* better ratings.
- **Votes are volume-driven:** total votes favour categories with more restaurants (see the analyst note in Finding 2).
- **No location or time data,** so area-wise or seasonal analysis was not possible.

---

## 🚀 Future Scope

- Test the online-vs-offline rating gap with a **statistical test** (t-test / Mann-Whitney U).
- Scale up to a larger Zomato dataset (cuisines, locations, reviews).
- Add **text analysis** on customer reviews.
- Build a **rating prediction model** from cost, votes, online order and booking features.
- Publish an interactive **Power BI / Streamlit dashboard**.

---

## 🗂 Repository Structure

```
zomato-data-analysis/
│
├── data/
│   └── Zomato_dataset.csv
├── notebook/
│   └── Zomato_Data_Analysis.ipynb
├── images/                  # charts used in this README
├── README.md
└── requirements.txt         # optional
```

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/zomato-data-analysis.git
cd zomato-data-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook notebook/Zomato_Data_Analysis.ipynb
```

> **Note:** make sure the file path in the notebook matches the dataset location, e.g. `pd.read_csv("../data/Zomato_dataset.csv")`.

---

## 👤 Author

**Mohd Rizwan (Rizzy)**
Final-year B.Tech student | Aspiring Data Analyst / Data Scientist · Hyderabad

🔗 [LinkedIn](https://www.linkedin.com/in/mohammedrizwan-ai/) · 💻 [GitHub](https://github.com/<your-username>)

⭐ *If you found this project useful, consider giving it a star!*
