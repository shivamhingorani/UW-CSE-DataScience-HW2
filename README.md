# Project 2 — Describing Data

## Overview

A descriptive statistics project analyzing King County, WA residential real estate sale prices. The dataset covers house sales in the Seattle metro area.

## What Was Built

A Jupyter notebook (`seattleRealEstate.ipynb`) that loads the King County housing dataset and computes summary statistics on sale prices:

- **Average price:** $540,088.14
- **Standard deviation:** $367,127.20

## Concepts

- Computing mean and standard deviation with `.mean()` and `.std()`
- String formatting for currency output
- Interpreting spread in a right-skewed distribution (the high standard deviation relative to the mean reflects expensive outliers)

## Repository Structure

```
(2) Describing Data/
├── README.md
└── src/                               ← Private submodule (code and data)
    ├── seattleRealEstate.ipynb        ← Descriptive statistics notebook
    └── kc_house_data.csv              ← King County house sale records
```
