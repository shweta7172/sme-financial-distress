# notebooks/README.md

## Running the Notebooks

The notebooks expect data files in the **same directory** as the notebook (or adjust paths as shown below).

### Option A — Place data in `notebooks/` (simplest)
Copy your data files directly into the `notebooks/` folder before running:
```
notebooks/
├── Responses.xlsx
├── 1year.arff
├── 2year.arff
├── 3year.arff
├── 4year.arff
└── 5year.arff
```

### Option B — Update paths in notebooks (cleaner)

In `Primary_Analysis.ipynb`, change:
```python
df = pd.read_excel("Responses.xlsx")
```
to:
```python
df = pd.read_excel("../data/raw/Responses.xlsx")
```

In `Secondary_Analysis.ipynb`, change:
```python
datasets = {
    "1stYear_5yrAhead": "1year.arff",
    ...
}
```
to:
```python
datasets = {
    "1stYear_5yrAhead": "../data/raw/1year.arff",
    ...
}
```

### Run Order

1. `Primary_Analysis.ipynb` — Survey analysis (no external dependencies)
2. `Secondary_Analysis.ipynb` — Bankruptcy prediction (requires all 5 `.arff` files)
