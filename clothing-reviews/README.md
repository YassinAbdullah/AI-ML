# Clothing reviews: did the customer like it?

Predicts whether a customer liked an item (4–5 stars) or not (1–2 stars) from their review, using the [Women's E-Commerce Clothing Reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews) dataset.

**Best result:** TF-IDF on review text + title, with logistic regression: test dislike F1 **0.816**, up from 0.765 for the TF-IDF + neural network baseline by [Mazen](https://github.com/MazenHERO).

| File | Contents |
| --- | --- |
| `Clothing_Reviews_final.ipynb` | The best run, start to finish |
| `Clothing_Reviews.ipynb` | All experiments, including the ones that didn't help |
| `results.csv` | Scores for each run |

To rerun, download the dataset CSV from Kaggle into this folder.
