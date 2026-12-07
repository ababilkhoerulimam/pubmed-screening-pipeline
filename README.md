<div align="center">
  <h1>PubMed Screening Assistant</h1>
  <p><strong>A student project for screening PubMed abstracts</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Language-Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Source-PubMed-blue?style=flat-square" alt="PubMed">
  </p>
  <p>We used 500 abstracts about cancer immunotherapy and cardiovascular disease. You can search for abstracts with a few keywords, see their topics, and read short summaries.</p>
</div>

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)

## Results

- The [screening results](data/outputs/screen_results.csv) show 50 abstracts from an example search, with similarity scores, topics, and summaries.
- The [analysis results](data/outputs/research_outputs.csv) show the clusters and summaries for all 500 abstracts.
- The [TextRank and LSA summaries](data/clusters/summaries.csv) let you compare the two methods side by side.

## How to Run

Use Python 3.12. Open PowerShell in the repo folder and run these commands to set up a virtual environment and open Jupyter.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter-notebook.exe
```

1. To fetch the data again, run the [data collection notebook](notebooks/pubmed_screening_assistant.ipynb) from top to bottom. It downloads, filters, and cleans the abstracts, then saves them to [corpus_handover.csv](data/processed/corpus_handover.csv).
2. To use the data already in the repo, start with the [analysis notebook](notebooks/main.ipynb). Run it from top to bottom to build text features, group abstracts, try a search, and generate summaries. Gensim downloads the GloVe model on the first run.

Both notebooks use the same `data/` folder whether you run them from the repo root or from `notebooks/`.

## Data Folders

| Folder | What's inside |
| --- | --- |
| [data/raw](data/raw) | Search results, PMID lists, and XML responses from PubMed. |
| [data/processed](data/processed) | Filtered and cleaned abstracts. See the [data dictionary](data/processed/README_handover.md) for column details. |
| [data/features](data/features) | Text feature matrices, embeddings, and the models used to build them. |
| [data/clusters](data/clusters) | Clustering results, LDA topics, plots, and abstract summaries. |
| [data/outputs](data/outputs) | Analysis tables and an example screening result. |

The data collection notebook builds `corpus_clean.csv` during preprocessing and exports `corpus_handover.csv` for the analysis notebook. The saved copies have the same contents.
