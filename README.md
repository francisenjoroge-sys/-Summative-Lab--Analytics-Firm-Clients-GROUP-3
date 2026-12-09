# Customer Reviews Analysis – NLP, Time Series & Neural Networks

Summative lab (C09 · M08): we analyse **997 Amazon reviews** of e-readers, tablets and TV mounts
(Barnes & Noble Nook, Kindle Fire, …) written between **May 2000 and July 2014**.

| Part | Technique | Question |
|---|---|---|
| 1 | NLP (cleaning, unigrams, bigrams) | What do customers talk about, and how do they feel? |
| 2 | Time series (resampling, rolling mean, ADF test, ARIMA) | How do review volume and ratings evolve over time? |
| 3 | Neural network on TF-IDF features | Can we predict the 1–5 star rating from the review text? |

## Key results (taken from the notebook outputs)

* Reviews are **77 %** positive (768 / 997); **580** are 5-star.
* **98.3 %** of the reviews were written between 2010 and 2014; volume peaks in Nov–Feb (holiday season).
* Monthly review counts are non-stationary (ADF p = 0.91) and become stationary after one difference (p = 0.017).
  On the last 6 months, ARIMA(1,0,1) had the lowest test error (MAE 6.96).
* The neural network reaches **58.0 %** test accuracy, but this equals always predicting "5 stars"
  (116 of 200 test reviews). It recognises 5-star reviews well (F1 0.74) and almost none of the others.
  See the reflections in `notebooks/part4_reflections.ipynb` for improvement ideas.

## Repository structure

```
.
├── README.md                    <- you are here
├── CONTRIBUTIONS.md             <- who did what (cells, files, branches)
├── LICENSE
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── C09_M08_full_notebook.ipynb   <- complete, unmodified notebook
│   ├── part1_nlp.ipynb               <- Member 1
│   ├── part2_time_series.ipynb       <- Member 2
│   ├── part3_neural_network.ipynb    <- Member 3
│   ├── part4_reflections.ipynb       <- Member 4
│   ├── DATA_README.md
│   └── amazon_reviews_lab (1).csv    <- dataset (add it here, see DATA_README.md)
├── docs/
│   ├── GIT_WORKFLOW.md          <- how we collaborate and prove contributions
│   └── Customer_Reviews_Presentation.pptx
└── scripts/
    └── split_notebook.py        <- re-creates the 4 parts and checks they match the original
```

## How the notebook was divided

The four part-notebooks contain the cells of the full notebook **exactly as they are** (code,
text and saved outputs are unchanged). Each analysis cell loads the data itself, so every part
runs on its own. `python scripts/split_notebook.py` re-creates the parts and verifies this.
Details per member: [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## Run it

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd notebooks                       # the CSV must be in this folder
jupyter lab
```

NLTK resources (`punkt`, `stopwords`, `wordnet`) are downloaded by the notebook itself.
The notebook was last run with Python 3.14 (see its metadata).

## Team

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for names and GitHub usernames.
