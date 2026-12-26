# DishTag

**Name:** Yashaswi Vunnam  
**Registration Number:** 26BCE0718

**What can a restaurant's listing tell us about the cost of a meal for two in Bengaluru?**

This project takes a Zomato scrape from raw listings to a model-ready dataset. The product question is whether a restaurant's neighbourhood, type, cuisines, online ordering and table booking are enough to estimate its listed cost for two.

[View the executed notebook on GitHub](RestoBudget.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/yeashaswi/RestoBudget/blob/main/RestoBudget.ipynb)

## What came out of the analysis

- **51,717 scrape rows became 12,453 branch records.** The same branch appeared across multiple listing contexts. Removing the URL query string exposed 39,264 repeat appearances.
- **₹400 was the median listed cost for two.** The median stayed at ₹400 when branches with conflicting recorded prices were excluded.
- **Price had the strongest held-out signal.** On the same 1,887 complete-case holdout branches, ridge regression reached R² of **0.759** for price, **0.299** for rating and **0.280** for votes. Price MAE was about **₹147**, compared with **₹262** for a training-median baseline.

## Problems and fixes

| Problem in the source | What the notebook does |
|---|---|
| Distinct full URLs made repeated restaurant appearances look unique. | Strips query strings and fragments, audits conflicts, and keeps one observed record per canonical listing. |
| Ratings included `NEW`, `-` and inconsistent spacing. Costs used thousands separators. | Counts the irregular forms before parsing and keeps unavailable outcomes missing. |
| Restaurant type and cuisines could contain multiple tags. | Multi-hot encodes the tags. The vocabulary is learned from training data, with separate buckets for rare and missing values. |
| Rating and votes are often unavailable for a new listing. Branches of one brand can also appear multiple times. | Uses five listing-time inputs and splits the data by normalized restaurant name so the same name cannot cross into the holdout. |
| Expensive listings can skew the mean. | Flags outliers using IQR and uses medians and quartiles to describe prices. Plausible high prices are retained. |

## Results files

[Target comparison](target_comparison.csv) · [Data quality audit](source_audit.csv) · [Branch conflicts](branch_conflicts.csv) · [Numeric outliers](numeric_outliers.csv) · [Feature manifest](manifest.json)

## Reproduce the results

The notebook includes saved tables and figures, so reviewers can read the analysis on GitHub without running cells. To rerun it, open it in Colab, upload `zomato.csv` or `zomato.csv.zip` through the Files pane, then choose **Runtime → Run all**. The notebook exports the cleaned cohort, train and holdout matrices, audit tables and feature manifest.

The saved analysis used the supplied Zomato scrape. A public dataset with the same schema is available from [Kaggle](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants). The raw source includes contact fields and review text and is distributed through the dataset provider.

The results describe historical listed prices. The observed price is an approximation, and the target comparison covers branches with all three outcomes available.
