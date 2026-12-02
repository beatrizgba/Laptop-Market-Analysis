# 💻 Laptop Market Analysis

An Exploratory Data Analysis (EDA) project developed in **Python** to investigate the modern laptop market. This project explores pricing patterns, compares brands, and analyzes how hardware specifications influence laptop prices.

---

# 📊 Executive Summary

This analysis identified the main factors influencing laptop prices and revealed clear market segmentation based on hardware specifications.

### Key Findings

- 💻 Dataset with **200 laptops** from **11 different brands** (HP and ASUS have the largest portfolios, with 36 models each).
- 💰 Laptop prices follow a **right-skewed distribution**: the mean (USD 1,416) is about 23% higher than the median (USD 1,152), pushed up by a smaller group of premium devices.
- 🏷️ Brands adopt different pricing strategies, ranging from budget-friendly to premium positioning.
- 💾 From 4 GB to 32 GB and 96 GB, higher RAM capacity is associated with higher average prices. The 64 GB group breaks this pattern because of a data quality issue (see [Data Quality Note](#%EF%B8%8F-data-quality-note)).
- 🖥️ Premium CPU models consistently appear in more expensive laptops.
- ⚡ Performance Level has a strong positive relationship with laptop pricing.
- 📈 Hardware specifications are the primary drivers of price variation.

---

# 📈 Main Results

## Price Distribution

![Price Distribution](images/price_distribution.png)

The histogram shows that most laptops are concentrated in the entry-level and mid-range price segments, while premium devices create a long right tail in the distribution.

---

## Average Price by Brand

![Average Price by Brand](images/average_price_brand.png)

Brands present distinct pricing strategies. Some manufacturers focus on premium products, while others compete in the budget segment.

---

## Average Price by RAM Capacity

![Average Price by RAM](images/ram_average_price.png)

Average price grows with RAM capacity for most groups, indicating that memory size is an important pricing factor. The 64 GB group is the exception: all 12 laptops in it are listed between USD 202 and USD 336, which is not plausible for high-end machines and points to a data entry problem rather than a real market pattern.

---

## Top 10 CPUs by Average Laptop Price

![CPU Analysis](images/top_cpu_price.png)

High-end processors are consistently associated with premium laptops, while entry-level CPUs dominate lower-priced devices.

---

## Average Price by Performance Level

![Performance Level](images/performance_level.png)

Performance Level presents a strong relationship with laptop prices. Higher performance categories correspond to higher average prices.

---

# ⚠️ Data Quality Note

While reviewing the results, an inconsistency stands out: **all 12 laptops with 64 GB of RAM** (for example, the Apple MacBook Pro 16" with an M5 Max chip and the Razer Blade 16) are priced between **USD 202 and USD 336**, even though they are classified as *Tier 1: Enthusiast*. For comparison, the other Enthusiast laptops average well above USD 2,000.

These records are very likely price-entry errors. They affect:

- the average price of the 64 GB group;
- the minimum price and the spread of the *Tier 1: Enthusiast* group;
- the overall distribution, to a lesser extent.

The conclusions above should be read with this limitation in mind. The next iteration of this project will treat these records explicitly (flagging them as outliers, excluding them, or comparing results with and without them).

---

# 📌 Project Objectives

The main objectives of this project are:

- Explore the laptop dataset.
- Perform descriptive statistical analysis.
- Identify pricing patterns.
- Compare laptop brands.
- Analyze the relationship between hardware specifications and prices.
- Generate business insights through data visualization.

---

# 📂 Dataset

The dataset contains information about modern laptops, including:

- Brand
- CPU
- RAM
- Storage
- GPU
- Display
- Operating System
- Performance Level
- Price (USD)

---

# 🛠️ Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

# ▶️ How to Run

```bash
git clone https://github.com/beatrizgba/Laptop-Market-Analysis.git
cd Laptop-Market-Analysis
pip install -r requirements.txt
jupyter notebook main.ipynb
```

---

# 🔍 Analysis Workflow

## Step 1 — Dataset Overview

- Dataset preview
- Dataset dimensions
- Missing values
- Duplicate rows
- Data types
- Summary statistics

---

## Step 2 — Descriptive Statistics

- Average price
- Median price
- Minimum and maximum price
- Standard deviation
- Coefficient of variation
- Quartile analysis
- Distribution interpretation

---

## Step 3 — Brand Analysis

- Average price by brand
- Most expensive brand
- Least expensive brand
- Number of laptops by brand

---

## Step 4 — Data Visualization

Visualizations created during the analysis:

- Number of Laptops by Brand
- Price Distribution (Histogram)
- Laptop Price Distribution (Boxplot)
- Average Price by Brand

---

## Step 5 — RAM Analysis

- RAM extraction and cleaning
- Average price by RAM capacity
- Number of laptops by RAM capacity

---

## Step 6 — CPU Analysis

- Available CPU models
- Number of laptops by CPU
- Average price by CPU
- Top 10 most expensive CPUs
- Top 10 most common CPUs

---

## Step 7 — Performance Level Analysis

- Number of laptops by Performance Level
- Average price by Performance Level

---

# 📊 Final Analysis

The exploratory data analysis revealed several important market patterns.

### Price Distribution

Laptop prices are **not evenly distributed**. Most products belong to the entry-level and mid-range segments, while premium laptops create a right-skewed distribution by substantially increasing the average price.

### Brand Positioning

Brands follow different market strategies. Some manufacturers clearly target the premium segment, while others prioritize affordability and larger product portfolios.

### Hardware Impact

Hardware specifications have a significant influence on laptop prices.

Among all analyzed components:

- Higher RAM capacities are associated with higher prices.
- Premium CPU models are found in more expensive laptops.
- Higher Performance Levels consistently correspond to higher average prices.

### Market Segmentation

The dataset demonstrates a clear segmentation of the laptop market into entry-level, mid-range, and premium categories. Hardware specifications become increasingly sophisticated as prices rise.

---

# 💡 Business Insights

- Premium hardware significantly increases laptop prices.
- RAM capacity is an important indicator of laptop price (once the inconsistent 64 GB records are taken into account).
- CPU selection strongly impacts product positioning.
- Performance Level effectively summarizes the relationship between specifications and pricing.
- Manufacturers adopt distinct pricing strategies to compete in different market segments.

---

# 🚀 Future Improvements

Possible extensions of this project include:

- GPU analysis
- Storage capacity analysis
- Screen size analysis
- Correlation matrix
- Feature engineering
- Interactive dashboards using Plotly
- Dashboard development with Streamlit
- Machine Learning model for laptop price prediction
- Explicit treatment of the inconsistent 64 GB price records

---

# 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Data Aggregation with Pandas
- Data Visualization with Matplotlib
- Business Insight Generation
- Data Storytelling

---

# 📁 Project Structure

```
Laptop-Market-Analysis/
│
├── images/                              # Charts used in this README
│   ├── average_price_brand.png
│   ├── brand_quantity.png
│   ├── performance_level.png
│   ├── price_boxplot.png
│   ├── price_distribution.png
│   ├── ram_average_price.png
│   └── top_cpu_price.png
│
├── main.ipynb                           # Full analysis notebook
├── modern_laptops_kaggle_dataset.csv    # Dataset (Kaggle)
├── requirements.txt
└── README.md
```

---

# 👩‍💻 Author

**Beatriz Almeida**

Computer Science student transitioning into data analytics.

[LinkedIn](https://www.linkedin.com/in/beatrizgbalmeida/) · [GitHub](https://github.com/beatrizgba) · [Email](mailto:beatrizgbalmeida@gmail.com)
