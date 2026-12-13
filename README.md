# Two-stage fashion recommender (H&M)

Recommend the 12 articles each customer is most likely to buy next week:
retrieve candidates from five sources, then rank them with LightGBM LambdaRank.

Everything is in one notebook, `notebooks/fashion_recommender.ipynb`.

## Run

1. Accept the rules at
   <https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/rules>.
2. Then:

```bash
uv sync
uv run kaggle auth login
uv run jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=7200 notebooks/fashion_recommender.ipynb
open reports/index.html
```

If the command-line login does not work, download `articles.csv`, `customers.csv` and
`transactions_train.csv` (or the zip) from the competition's Data tab into `data/raw/` and skip the login.

The notebook downloads three CSV files into `data/raw`, keeps its outputs, and writes:

| Page | Contents |
|---|---|
| `reports/index.html` | everything on one page: findings, how the model was built, and all sections below |
| `reports/eda.html` | exploratory analysis |
| `reports/filtering.html` | time split, filters, leakage checks |
| `reports/features.html` | candidate sources and ranker features |
| `reports/predictions.html` | MAP@12, segments, latency, examples |

Test-week predictions go to `data/outputs/` (not committed).

## Data licence

H&M competition data, non-commercial and research use only. Do not commit or share `data/`.
The pages in `reports/` show aggregates and a few shortened customer ids.
