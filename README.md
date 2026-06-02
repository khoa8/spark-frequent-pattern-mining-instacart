# Market Basket Analysis with FP-Growth on Instacart Data

This repository is a cleaned GitHub portfolio version of a coursework exercise on **Frequent Pattern Mining** using the Instacart Online Grocery Shopping Dataset 2017.

The project demonstrates how to use **PySpark MLlib FP-Growth** to build transaction baskets, identify frequent product itemsets, and interpret association rules for market basket analysis.

## Overview

Market basket analysis is commonly used to study which items tend to be purchased together. In this project, each Instacart order is represented as a basket of products. FP-Growth is then used to discover frequent itemsets and association rules such as:

```text
{Organic Raspberries, Organic Hass Avocado} -> {Bag of Organic Bananas}
```

These rules can be useful for exploratory analysis, basket-completion ideas, cross-selling, and product-placement decisions.

This project is **not** presented as a production recommender system or a research paper. It is a cleaned, reproducible portfolio version of a coursework notebook.

## Problem Statement

Given historical grocery order data, the goal is to:

1. Load and inspect the Instacart relational CSV files.
2. Preprocess product-level order records into basket-level transactions.
3. Apply the FP-Growth algorithm using PySpark.
4. Find the most popular products and frequent product combinations.
5. Generate and interpret association rules using support, confidence, and lift.
6. Perform basic held-out recommendation sanity checks.

## Dataset

This project uses the public **Instacart Online Grocery Shopping Dataset 2017**.

Expected files:

| File | Description |
|---|---|
| `order_products__train.csv` | Product-level records for train orders |
| `orders.csv` | Order-level metadata, including `user_id`, order sequence, day/hour, and evaluation set |
| `products.csv` | Product names and product metadata |
| `aisles.csv` | Aisle metadata |
| `departments.csv` | Department metadata |

The dataset files should be placed under:

```text
data/
```

The raw CSV files are intentionally excluded from version control because of dataset size and licensing/usage restrictions. See [`data/README.md`](data/README.md) for setup instructions.

### Target Variable

There is no target variable. This is an **unsupervised learning** task. The model discovers product co-occurrence patterns rather than predicting a supervised label.

## Methods / ML Workflow

The notebook follows this workflow:

1. **Environment setup**
   - Google Colab setup for PySpark
   - Local macOS setup instructions

2. **Data loading**
   - Load `order_products__train.csv`, `orders.csv`, `products.csv`, `aisles.csv`, and `departments.csv`

3. **Exploratory data analysis**
   - Check row counts and schemas
   - Analyze basket sizes
   - Identify top products, departments, and aisles

4. **Preprocessing**
   - Join product metadata
   - Group products by `order_id`
   - Create FP-Growth baskets using `collect_set(product_name)`

5. **Modeling**
   - Train PySpark MLlib `FPGrowth`
   - Extract frequent itemsets
   - Generate association rules

6. **Evaluation and interpretation**
   - Inspect support, confidence, and lift
   - Apply the model to a held-out basket split
   - Run a simple masked-item recall sanity check

## Key Results

Using the provided train-order subset:

- `order_products__train.csv` contains **1,384,617** order-product rows.
- The train subset contains **131,209** unique baskets.
- There are **39,123** unique products appearing in the train subset.
- The average basket size is approximately **10.55** products.
- The median basket size is **9** products.

The most frequent products include:

| Rank | Product | Count |
|---:|---|---:|
| 1 | Banana | 18,726 |
| 2 | Bag of Organic Bananas | 15,480 |
| 3 | Organic Strawberries | 10,894 |
| 4 | Organic Baby Spinach | 9,784 |
| 5 | Large Lemon | 8,135 |
| 6 | Organic Avocado | 7,409 |
| 7 | Organic Hass Avocado | 7,293 |
| 8 | Strawberries | 6,494 |
| 9 | Limes | 6,033 |
| 10 | Organic Raspberries | 5,546 |

Representative frequent product pairs include:

| Product Pair | Frequency |
|---|---:|
| Organic Strawberries + Bag of Organic Bananas | 3,074 |
| Organic Hass Avocado + Bag of Organic Bananas | 2,420 |
| Organic Baby Spinach + Bag of Organic Bananas | 2,236 |
| Organic Avocado + Banana | 2,216 |
| Organic Strawberries + Banana | 2,174 |

Example association rules often involve bananas, organic produce, and fresh grocery items. These results should be interpreted as product co-occurrence patterns, not causal relationships.

## How to Run

### Option 1: Google Colab

1. Open `notebooks/instacart_fp_growth_market_basket_analysis.ipynb` in Google Colab.
2. Create a folder named `data/` in the Colab runtime.
3. Upload the required CSV files into `data/`.
4. Run the notebook from top to bottom.

The notebook includes a Colab setup cell that installs PySpark when needed.

### Option 2: Local macOS

Install Java and dependencies:

```bash
brew install openjdk@11
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Place the CSV files in:

```text
data/
```

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Then open:

```text
notebooks/instacart_fp_growth_market_basket_analysis.ipynb
```

## Repository Structure

```text
spark-frequent-pattern-mining-instacart/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── images/
└── notebooks/
    └── instacart_fp_growth_market_basket_analysis.ipynb
```

## Skills Demonstrated

- PySpark DataFrame operations
- Spark MLlib FP-Growth
- Frequent pattern mining
- Association rule interpretation
- Market basket analysis
- Reproducible notebook structure
- Basic evaluation for unsupervised recommendation-style workflows
- Clean GitHub project organization

## Limitations

- The notebook uses `order_products__train.csv`; incorporating `order_products__prior.csv` would provide a larger transaction history.
- FP-Growth models item co-occurrence only. It does not model user identity, product sequence, price, seasonality, or time-aware behavior.
- Association rules are not causal claims.
- The held-out split and masked-item recall are lightweight sanity checks, not a full recommender-system benchmark.
- Very popular products can dominate association rules; support, confidence, and lift should be interpreted together.

## Dataset Availability and Usage Notes

The Instacart dataset was released publicly for analysis and is commonly distributed through Instacart/Kaggle dataset pages. The original Instacart release described the dataset as provided as-is for non-commercial use. Please review the current dataset page and terms before redistributing raw files.

Recommended practice for this repository:

- Do not commit raw CSV files to GitHub.
- Keep only `data/README.md` under version control.
- Download the dataset and place the CSV files in `data/`.

## Portfolio Note

This project is intended as a cleaned portfolio version of a coursework exercise. It emphasizes reproducibility, code quality, PySpark workflow design, and honest interpretation of frequent pattern mining results.
