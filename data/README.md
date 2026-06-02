# Data Setup

This repository does not include the raw Instacart CSV files.

## Expected Files

Place the following files in this `data/` directory before running the notebook:

```text
data/
├── aisles.csv
├── departments.csv
├── order_products__train.csv
├── orders.csv
└── products.csv
```

Optional, if you want to extend the project:

```text
data/
└── order_products__prior.csv
```

## Dataset Source

Use the Instacart Online Grocery Shopping Dataset 2017 from the official Instacart/Kaggle dataset source. Review the current dataset terms before downloading or redistributing the files.

The original Instacart release described the dataset as provided as-is for non-commercial use.

## Why Data Is Not Committed

The raw CSV files are excluded from GitHub because:

1. They are relatively large.
2. Dataset usage terms may restrict redistribution.
3. Keeping data out of version control makes the repository cleaner and easier to clone.

## Google Colab Instructions

When running in Colab:

1. Create a folder named `data/` in the Colab file browser.
2. Upload the CSV files listed above.
3. Run the notebook.

The notebook automatically searches for common relative data paths such as:

```text
data/
../data/
/content/data/
```
