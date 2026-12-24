# What Drives the Price of a Car?
**BH-AI2604 · Practical Application 11.1**

📓 **Notebook:** [prompt_II.ipynb](prompt_II.ipynb)

## Problem
A group of used car dealers wants to fine-tune their inventory. Using ~426,000 used car listings, I built regression models to find which factors drive listing price.

## Approach
- Cleaned and deduplicated the data down to ~136,000 passenger vehicles (work trucks excluded).
- Modeled log price so effects read as percentages.
- Compared Linear Regression (degree 1–3) and Lasso (degree 2–3) with 5-fold cross-validation and grid search.
- Chose simple Linear Regression for interpretability: degree 3 was only ~0.6% more accurate.
- Typical error (MAE) is about $3,870 per car; the model explains ~72% of the variation in log price.

## Findings for dealers
Cars list higher when they're in excellent condition, newer with fewer miles, and when they're SUVs with 4-wheel drive.

- **Reconditioning:** A Good car lists about 13% higher once it's Excellent.
  - *So reconditioning pays when it costs less than about 13% of what the car is worth today.*
- **SUVs and 4WD:** SUVs list about 18% above comparable sedans, and 4WD lists about 29% above comparable front-wheel drive.
  - *So bringing more SUVs and 4WDs into inventory drives more dollars through your business.*
- **Luxury:** Luxury brands list about 50% higher when new, but lose about 9.7% of their value a year versus 7.9% for standard brands.
  - *So if you deal in luxury, buy them young and move them quickly.*
- **California emissions (CARB) states:** little effect on price (about 0.5%).
  - *So don't adjust prices for CARB compliance.*
 
Before acting on any of these, weigh them against acquisition and reconditioning costs and time to sell.

![Key price drivers](images/key_coefficients.png)

*Note: the 8+ cylinder effect is inflated because some pickup trucks were unlabeled in the data.*

## Next steps
- Impute missing body types from make and model, then refit, to remove the trucks that leaked in.
- Look into data-quality questions: low-priced specialty-tier cars and the unknown-fuel listings.
- These are listing prices, not sale prices; actual sales data would sharpen the findings.

## Data
Source: Kaggle used cars dataset (provided by the course). The notebook downloads it automatically; see `data/README.md`.
