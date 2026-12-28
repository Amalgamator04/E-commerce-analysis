# E-commerce Sales Analysis

## Problem, solution & my contribution

### Problem
Retail transaction data contains useful signals about sales, profit, customer segments, products, discounts, and shipping. Looking at raw rows alone makes it difficult to spot patterns or turn the data into business questions.

### Solution
I used the Sample Superstore dataset to explore the data with Python notebooks and create visual analysis that makes business measures easier to inspect.

### What I implemented
- Loaded the CSV dataset into pandas for notebook-based analysis.
- Explored order, customer, geographic, product, sales, discount, and profit fields.
- Used Python's data-analysis and visualization ecosystem, including Plotly, to examine the dataset.
- Organized the work into Jupyter notebooks and supporting question/answer artifacts.

### Engineering considerations
The notebook workflow relies on the source CSV being available at the expected path and uses a specified text encoding. Reproducible analysis therefore depends on keeping the dataset and notebook environment aligned.

### Value demonstrated
This project demonstrates a practical analytics workflow: working with a business dataset, exploring relevant measures, and using visualizations to support data-driven discussion. It does not claim a quantified business improvement or a production dashboard.


A Jupyter Notebook project exploring the Sample Superstore retail dataset. The analysis uses Python data tools to inspect order-level data and build interactive visualizations around sales, profit, products, customers, and shipping.

## Dataset

The repository includes `Sample - Superstore.csv`, which contains fields such as:

- Order and shipping dates
- Customer, segment, and geographic details
- Product category and sub-category
- Sales, quantity, discount, and profit

## Tools

- Python
- pandas
- NumPy
- Plotly
- Jupyter Notebook

The notebooks also reference common visualization libraries such as Matplotlib and Seaborn.

## Repository contents

| File | Description |
| --- | --- |
| `E-commerce.ipynb` | Main exploratory analysis notebook |
| `analysis.ipynb` | Additional analysis notebook |
| `Sample - Superstore.csv` | Source dataset |
| `requirements.txt` | Python package requirements |
| `answers`, `questions`, `cleaned_data` | Supporting project artifacts |

## Getting started

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open either notebook and run the cells in order. Keep the CSV in the expected project location, or update the notebook's `read_csv` path if you move the dataset.

## Analysis workflow

1. Load the Superstore CSV into a pandas DataFrame.
2. Inspect columns and records to understand the dataset.
3. Explore business measures including sales and profit.
4. Use Plotly to create interactive charts.
5. Review the notebook outputs and supporting question/answer files.

## Reproducibility notes

- The notebook reads the CSV using the `latin-1` encoding.
- The requirements file is a lightweight dependency list rather than a fully locked environment.
- Results depend on the dataset and the notebook cells being executed in sequence.

## Further work

Potential extensions include a documented data-cleaning pipeline, reusable analysis functions, a dashboard, and deeper analysis of discount impact, regional performance, and product profitability.
