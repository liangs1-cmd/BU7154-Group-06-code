# BU7154 Group 06 – What makes an online review helpful?

BU7154 Foundations of Business Analytics, Trinity College Dublin (2026–27), Amazon Reviews project option.

## Research question

Do review signals predict helpfulness differently for search and experience products, and does emotional language help video game reviews but hurt industrial product reviews?

## Data

- Source: Amazon Reviews 2023 (McAuley Lab, UC San Diego), https://amazon-reviews-2023.github.io/
- Categories: Industrial_and_Scientific (search product) and Video_Games (experience product)
- A random sample of 20,000 reviews per category (reservoir sampling), drawn with the group seed BU7154G06
- The raw and sampled data files are not stored in this repository because of their size. Running the notebooks with the same seed reproduces the samples exactly.

## Files

| File | Steps | Content |
|---|---|---|
| Data1_Steps1-4_Industrial_and_Scientific.ipynb | 1, 2, 4 | Download, sampling, pilot file and review features, executed for Industrial_and_Scientific |
| Data1_Steps1-4_Video_Games.ipynb | 1, 2, 4 | The same steps, executed for Video_Games |
| Data2_Step4b_Text_Variables.ipynb | 4b | Text-mining variables (usage_time, detail_rate, two_sided) for both categories, validation against blind GenAI and human coding, diagnostic logit |
| Analysis1_Steps5-6.ipynb | 5, 6 | Poisson and Negative Binomial count models of helpful votes with the Data 2 text variables, for both categories |
| BU7154_Group06_Analysis2.ipynb | 7, extension | Logistic regression for highly helpful reviews (Step 7) and Negative Binomial models with category interactions (extension) |
| Step4b_validation_*.xlsx / .csv, Step4b_holdout_human.xlsx, Step4b_flagged_check.xlsx | 4b | Validation evidence: blind sample, GenAI codes, answer key, agreement results, human coding of 60 hold-out reviews and a check of 120 flagged reviews |


## How to reproduce

Run the notebooks in this order in Google Colab (seed BU7154G06 throughout):

1. **Data1_Steps1-4_*.ipynb**: upload Warriner_VAD_Lexicon.xlsx to MyDrive/reviews_project, set CATEGORY in the Settings cell and run all cells. Output: `<category>_features.csv`.
2. **Data2_Step4b_Text_Variables.ipynb**: upload the two `_features.csv` files, `Step4b_validation_ai.xlsx` and `Step4b_holdout_human.xlsx` to the Colab Files panel and run all cells. Output: `<category>_features_4b.csv`.
3. **Analysis1_Steps5-6.ipynb** and **BU7154_Group06_Analysis2.ipynb**: upload the two `_features_4b.csv` files and run all cells.
