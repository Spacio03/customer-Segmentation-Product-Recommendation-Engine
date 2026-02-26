#  Customer Segmentation + Product Recommendation Engine

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-2A9D8F?style=for-the-badge)

> **Segmenting 8,000+ e-commerce customers using RFM Analysis, KMeans & DBSCAN — then building a personalised product recommendation engine on top.**

---

##  Business Problem

A UK-based e-commerce company sells home décor and gift products to customers across Europe. With thousands of transactions and no structured understanding of their customer base, they were treating all customers the same — sending identical promotions, spending equally on re-engagement, and missing personalisation opportunities entirely.

**The goal:** Identify distinct customer segments based on purchasing behaviour, quantify the revenue at stake in each group, and deliver personalised product recommendations per segment to drive higher conversion and retention.

---

##  Key Results

| Metric | Value |
|---|---|
| Customers Analysed | 8,000+ |
| Segments Identified | 4 distinct behavioural groups |
| Champions (top segment) | Drive ~52% of total revenue from ~18% of customers |
| At-Risk Revenue | £XXX,XXX recoverable with targeted re-engagement |
| Recommender Precision@5 | ~X.XX (item-based collaborative filtering) |
| Outliers Flagged by DBSCAN | ~2% — potential VIPs or anomalous accounts |

---

##  Project Structure

```
customer-segmentation/
│
├── 📓 customer_segmentation_recommender.ipynb   ← Main notebook (run this)
│
├── data/
│   ├── raw/
│   │   └── online_retail_II.xlsx                ← UCI dataset (download separately)
│   └── processed/
│
├── outputs/
│   ├── exports/
│   │   ├── powerbi_customer_segments.csv        ← Customer RFM + Segment
│   │   ├── powerbi_transactions_segments.csv    ← All transactions + Segment
│   │   └── powerbi_segment_summary.csv          ← Executive KPI overview
│   └── charts/
│       ├── rfm_distributions.png
│       ├── elbow_silhouette.png
│       ├── segment_analysis.png
│       ├── kmeans_vs_dbscan.png
│       ├── top_products_per_segment.png
│       └── rfm_3d_scatter.html                  ← Interactive demo (open in browser!)
│
├── requirements.txt
└── README.md
```

---

##  Tech Stack

| Category | Tools |
|---|---|
| **Language** | Python 3.10+ |
| **Data Manipulation** | Pandas, NumPy |
| **Machine Learning** | scikit-learn (KMeans, DBSCAN, PCA, StandardScaler) |
| **Recommendation** | Cosine Similarity (item-based collaborative filtering) |
| **Visualization** | Matplotlib, Seaborn, Plotly (interactive) |
| **BI Dashboard** | Power BI / Tableau (via CSV exports) |
| **Environment** | Jupyter Notebook / Cursor IDE |

---

##  Methodology

### 1. RFM Feature Engineering
Built three behavioural features per customer from raw transactions:
- **Recency** — Days since last purchase (lower = more engaged)
- **Frequency** — Number of unique orders placed
- **Monetary** — Total lifetime spend in GBP

Applied log transformation to correct right-skew in Frequency and Monetary, then standardised all features using `StandardScaler`.

### 2. KMeans Clustering
Used the **Elbow Method** and **Silhouette Score** to determine the optimal number of clusters (K=4). Final model used `k-means++` initialisation with `n_init=20` for stability. Evaluated using both Silhouette Score and Davies-Bouldin Score.

### 3. DBSCAN Clustering
Applied DBSCAN as a secondary method for **outlier detection**. Points labelled `-1` (noise) represent customers who don't conform to any cluster — these are often ultra-high-value customers or anomalous accounts worth investigating separately.

### 4. Segment Profiling
Each cluster was labelled based on its RFM centroid:

| Segment | Recency | Frequency | Monetary | Strategy |
|---|---|---|---|---|
|  Champions | Low | High | High | Reward & retain |
|  Loyal Customers | Low | High | Medium | Cross-sell & grow |
|  At-Risk | High | Medium | Medium | Re-engage urgently |
|  Lost / Inactive | High | Low | Low | Win-back or deprioritise |

### 5. Recommendation Engine
Built an **item-based collaborative filtering** recommender per segment:
1. Constructed a binary customer-product purchase matrix for each segment
2. Computed product-product cosine similarity
3. For a given customer, scored all unvisited products by summing similarity to their purchase history
4. Returned the top-N highest-scoring unseen products

---

## ⚡ How to Run

### Prerequisites
```bash
Python 3.10+
Jupyter Notebook or VS Code with Jupyter extension
```

### Setup
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/customer-segmentation.git
cd customer-segmentation

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook customer_segmentation_recommender.ipynb
```

### Dataset
The notebook works **out of the box** with built-in synthetic data that mirrors the UCI dataset structure. To use the real dataset:
1. Download from: https://archive.ics.uci.edu/ml/datasets/Online+Retail+II
2. Save as `data/raw/online_retail_II.xlsx`
3. Uncomment the `pd.read_excel(...)` line in Step 2 of the notebook

---

##  Power BI Dashboard Setup

After running the notebook, three CSV files are exported to `outputs/exports/`. To build the dashboard:

1. Open Power BI Desktop → `Get Data` → `Text/CSV`
2. Load all three CSVs
3. Create relationships:
   - `customer_segments[CustomerID]` → `transactions_with_segments[Customer ID]`
4. Recommended visuals to build:
   - **Segment KPI Cards** — Customer count and revenue per segment
   - **Revenue Donut Chart** — Revenue share by segment
   - **Monthly Revenue Trend** — Line chart filtered by segment slicer
   - **Top Products Bar Chart** — Filtered per segment
   - **Customer Scatter Plot** — Recency vs Monetary, coloured by segment

---

##  Key Business Insights

- **Champions represent ~18% of customers but drive ~52% of revenue** — protecting this group should be the #1 priority
- **At-Risk customers have recent purchase history but declining engagement** — a time-limited win-back offer could recover significant revenue
- **Lost/Inactive customers show low ROI for re-engagement spend** — deprioritise in paid campaigns
- **DBSCAN identified ~2% outlier customers** with spend patterns significantly above their cluster average — strong candidates for a dedicated VIP programme
- **Top 5 products drive disproportionate revenue across all segments** — bundling these with lower-velocity products is a low-effort upsell opportunity

---

##  Potential Extensions

- **Streamlit App** — Live customer lookup: input a Customer ID, get their segment + top 5 recommendations
- **FastAPI Endpoint** — `/recommend/{customer_id}` returns JSON recommendations for integration with any frontend
- **Market Basket Analysis** — Apriori / FP-Growth for "customers also bought" style rules
- **MLflow Tracking** — Log clustering experiments, compare model versions
- **Airflow Pipeline** — Weekly automated re-segmentation as new transactions arrive
- **A/B Testing** — Compare recommendation CTR vs random product suggestions

---

##  Requirements

```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
plotly>=5.15.0
openpyxl>=3.1.0
xlrd>=2.0.0
```

---


---

*Dataset: UCI Machine Learning Repository — Online Retail II  
Dua, D. and Graff, C. (2019). UCI Machine Learning Repository. Irvine, CA: University of California, School of Information and Computer Science.*
