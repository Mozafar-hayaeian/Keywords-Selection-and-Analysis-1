# Biomedical Keyword Extraction and Analysis

A comparative framework for extracting and evaluating representative keywords from biomedical research abstracts. It brings together statistical NLP baselines, title-aware candidate filtering, semantic representations, supervised ranking, and transformer-based keyword extraction, with evaluation against author-assigned keywords and external benchmarks.

<p align="center">
  <strong>Statistical NLP</strong> · <strong>Semantic Matching</strong> · <strong>Word Embeddings</strong> · <strong>Supervised Learning</strong> · <strong>Benchmark Evaluation</strong>
</p>

## Overview

The framework investigates how different keyword extraction strategies identify terms that represent the content of a biomedical document. It uses PubMed/Medline records containing a paper title, abstract, and author-provided keywords. The author keywords serve as reference labels for evaluating automatically generated candidates.

The experiments progress from established unsupervised methods to title-informed ranking, semantic features, supervised models, and a DeBERTa-based extraction system. The same evaluation perspective is then applied to three external benchmark datasets.

**Main implementation:** [Project1_Keywords_Selection_and_Analysis.ipynb](Project1_Keywords_Selection_and_Analysis.ipynb)

## Key capabilities

- Collect and organize biomedical publication metadata and abstracts from PubMed/Medline.
- Extract candidate keywords using TF-IDF, RAKE, YAKE, and TextRank.
- Improve candidate selection with fuzzy title matching and title-based semantic similarity.
- Represent candidates with Word2Vec embeddings and compare them with title-token embeddings using cosine similarity.
- Train supervised keyword-ranking models using author-provided keywords as reference labels.
- Evaluate SEKE, a DeBERTa-based keyword extraction approach with a mixture-of-experts routing layer.
- Compare performance on PubMed data and the Inspec, KDD, and SemEval2017 benchmark datasets.
- Report precision, recall, F1-score, and precision–recall AUC.

## Methodology and experiments

The notebook is organized as a sequence of experiments. Later stages reuse functions, variables, and prepared data from earlier stages; run the notebook cells in order rather than treating individual sections as independent scripts.

| Experiment | Approach | Purpose |
|---|---|---|
| Data preparation | PubMed/Medline | Build a dataset containing title, abstract, and author keywords |
| Baseline extraction | TF-IDF, RAKE, YAKE, TextRank | Generate up to 10 candidate keywords per abstract |
| Title-aware filtering | Fuzzy string matching | Generate up to 20 candidates and use title matching to select up to 10 |
| Semantic title matching | WordNet-based semantic similarity | Rank candidates by their maximum semantic similarity to title tokens |
| Embedding-based matching | Word2Vec + cosine similarity | Compare candidate and title-token embeddings |
| Supervised extraction | Logistic Regression, Gradient Boosting | Learn a ranking/prediction approach from author keyword labels using a 20% test split |
| Neural extraction | SEKE | Evaluate a DeBERTa-based keyword extraction model |
| Further ranking experiments | Embedding features and diversity | Test whether semantic features and diversity-aware selection improve the supervised baseline |
| External evaluation | Inspec, KDD, SemEval2017 | Examine how methods transfer to independent benchmark datasets |

### Extraction methods

| Method | Principle | Role in the experiments |
|---|---|---|
| TF-IDF | Term importance based on document and corpus-level frequency | Statistical baseline |
| RAKE | Keyword scoring based on word co-occurrence and candidate structure | Statistical baseline |
| YAKE | Unsupervised scoring using statistical characteristics of a document | Statistical baseline |
| TextRank | Graph-based ranking inspired by PageRank | Graph-based baseline |
| Fuzzy title matching | Approximate string similarity between candidate keywords and title text | Title-aware filtering |
| WordNet similarity | Semantic relatedness between candidate terms and title tokens | Semantic filtering |
| Word2Vec | Dense word representations compared using cosine similarity | Embedding-based filtering and features |
| Logistic Regression | Supervised classification/ranking baseline | Learning from author keyword labels |
| Gradient Boosting | Ensemble of decision trees | Supervised learning |
| SEKE | DeBERTa-based keyword extraction with mixture-of-experts routing | Neural extraction comparison |


### Deep Learning: SEKE

Trained and evaluated SEKE, a DeBERTa-based keyword extraction model with a Mixture-of-Experts architecture, using PyTorch and CUDA on an NVIDIA GeForce RTX 4060.

**Example PubMed evaluation:** F1@10 = 0.3553 across 153 evaluated documents.

![SEKE PubMed training and evaluation output](docs/images/seke/seke-pubmed-training.png.png)

See [SEKE training instructions](docs/SEKE_TRAINING.md) for the experimental workflow.

## Experimental results

The following values are transcribed from the precision–recall plots included with this project. They are the AUC values reported in the experiment legends; they are not recomputed in this README.

### PubMed experiments

| Experiment | TF-IDF | RAKE | YAKE | TextRank | Other evaluated methods |
|---|---:|---:|---:|---:|---|
| Task 3 — baseline | 0.035 | 0.002 | 0.018 | 0.012 | — |
| Task 4 — fuzzy title filter | 0.041 | 0.021 | 0.062 | 0.053 | — |
| Task 5 — WordNet title filter | 0.041 | 0.019 | 0.063 | 0.051 | — |
| Task 6 — Word2Vec title filter | 0.043 | 0.021 | 0.065 | 0.054 | — |
| Task 7 — supervised, 20% test | 0.036 | 0.002 | 0.020 | 0.017 | YAKE + title Word2Vec: 0.074; Logistic Regression: 0.089; Gradient Boosting: 0.125 |
| Task 8 — SEKE, 20% test | 0.036 | 0.002 | 0.020 | 0.017 | YAKE + title Word2Vec: 0.074; Logistic Regression: 0.089; Gradient Boosting: 0.125; SEKE: 0.111 |
| Task 9 — embeddings and diversity | — | — | — | — | YAKE + title Word2Vec: 0.074; Task 7 features: 0.125; + embedding features: 0.117; + embeddings and diversity (penalty 0.1): 0.116 |

The results show that title-aware and embedding-based filtering improve the YAKE baseline in these experiments. The supervised Gradient Boosting model obtains a higher reported AUC than the other Task 7 methods. In Task 9, adding embedding features or diversity does not improve on the Task 7 feature baseline in the reported experiment.

### External benchmark evaluation

| Dataset | TF-IDF | RAKE | YAKE | TextRank | Logistic Regression | Gradient Boosting | Task 9 variant | SEKE |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Inspec | 0.020 | 0.040 | 0.049 | 0.085 | 0.114 | 0.154 | 0.158 | **0.208** |
| KDD | 0.019 | 0.010 | 0.015 | 0.021 | 0.046 | **0.085** | 0.083 | 0.026 |
| SemEval2017 | 0.038 | 0.034 | 0.038 | 0.074 | 0.111 | 0.132 | 0.133 | **0.237** |

The strongest method varies by dataset: SEKE leads on Inspec and SemEval2017, while Gradient Boosting has the highest reported AUC on KDD. This variation makes dataset-specific evaluation important; results on one benchmark should not be assumed to generalize to another.

### Precision–recall visualizations

The figures below are the experiment plots generated for this project.

#### PubMed experiments

| Experiment | Precision–recall curve |
|---|---|
| Task 3 — baseline extractors | ![Task 3 precision–recall curves](docs/images/pr-curves-task-3.png) |
| Task 4 — fuzzy title filter | ![Task 4 precision–recall curves](docs/images/pr-curves-task-4.png) |
| Task 5 — WordNet title filter | ![Task 5 precision–recall curves](docs/images/pr-curves-task-5.png) |
| Task 6 — Word2Vec title filter | ![Task 6 precision–recall curves](docs/images/pr-curves-task-6.png) |
| Task 7 — supervised models | ![Task 7 precision–recall curves](docs/images/pr-curves-task-7.png) |
| Task 8 — SEKE comparison | ![Task 8 precision–recall curves](docs/images/pr-curves-task-8.png) |
| Task 9 — embeddings and diversity | ![Task 9 precision–recall curves](docs/images/pr-curves-task-9.png) |

#### External benchmark experiments

| Dataset | Precision–recall curve |
|---|---|
| Inspec | ![Inspec precision–recall curves](docs/images/pr-curves-task-10-inspec.png) |
| KDD | ![KDD precision–recall curves](docs/images/pr-curves-task-10-kdd.png) |
| SemEval2017 | ![SemEval2017 precision–recall curves](docs/images/pr-curves-task-10-semeval2017.png) |

## Repository structure

```text
.
├── Project1_Keywords_Selection_and_Analysis.ipynb
├── requirements.txt
├── data/
│   └── database.csv
├── benchmarks/
│   ├── README.md
│   └── [benchmark source archives]
├── results/
│   └── [saved evaluation tables]
└── docs/
    ├── SEKE_TRAINING.md
    ├── run_seke_task10.bat
    └── images/
        ├── seke/
        │   └── seke-pubmed-training.png
        ├── pr-curves-task-3.png
        ├── pr-curves-task-4.png
        ├── pr-curves-task-5.png
        ├── pr-curves-task-6.png
        ├── pr-curves-task-7.png
        ├── pr-curves-task-8.png
        ├── pr-curves-task-9.png
        ├── pr-curves-task-10-inspec.png
        ├── pr-curves-task-10-kdd.png
        └── pr-curves-task-10-semeval2017.png
```

The benchmark archive and results filenames are intentionally summarized here; see the corresponding directories for the exact files.

## Getting started

### Requirements

- Python 3.10 or 3.11
- pip
- Jupyter Notebook
- The packages listed in `requirements.txt`

Some experiments require additional resources or a separate environment, particularly the SEKE workflow and Word2Vec model.

### 1. Clone the repository

```bash
git clone https://github.com/Mozafar-hayaeian/Keywords-Selection-and-Analysis-1.git
cd Keywords-Selection-and-Analysis-1
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch the notebook

```bash
jupyter notebook
```

Open `Project1_Keywords_Selection_and_Analysis.ipynb` and execute the relevant cells sequentially.

## Reproducing the experiments

### PubMed dataset and Tasks 2–7

The repository includes the prepared dataset at `data/database.csv`. To reproduce the saved experiments using this snapshot, **do not rerun the data-collection step**: Task 1 collects records from PubMed/Medline and running it may replace the existing database file.

Start from the cells following data collection and run the notebook in order. The later tasks depend on functions, variables, and outputs created earlier in the notebook.

### Task 8 — SEKE on PubMed

1. Run the Task 8 export/preparation step in the notebook.
2. Clone the [SEKE keyword extraction repository](https://github.com/matejMartinc/SEKE_keyword_extraction) separately and follow [the SEKE training guide](docs/SEKE_TRAINING.md).
3. Train SEKE in its separate Conda environment using the documented default configuration.
4. Return to the notebook and run the evaluation step for the generated SEKE output.

### Task 9 — additional ranking features

Continue to the Task 9 section after the preceding experiments. This experiment evaluates embedding features and a diversity-aware selection variant against the Task 7 feature baseline. The Word2Vec model download step is only needed if the required model is not already available.

### Task 10 — external benchmark datasets

The repository contains the source archives for the Inspec, KDD, and SemEval2017 datasets in `benchmarks/`.

1. Run Task 10, step 1 to prepare benchmark data and SEKE inputs.
2. Run Task 10, step 2 to generate outputs from the four baseline extractors.
3. Follow the Task 10 instructions in [docs/SEKE_TRAINING.md](docs/SEKE_TRAINING.md) to train SEKE separately for each benchmark dataset.
4. Return to the notebook and run Task 10, step 3 to calculate and compare the evaluation results.

For SEKE-specific environment setup, training commands, and dataset preparation details, see [docs/SEKE_TRAINING.md](docs/SEKE_TRAINING.md).

## Dataset and evaluation

### PubMed data

The main dataset is stored in `data/database.csv` and contains the document information used throughout the PubMed experiments:

- `title` — publication title.
- `abstract` — abstract text.
- `keywords` — author-provided keywords used as reference labels.

The collection stage targets biomedical publications from PubMed/Medline. The saved CSV is the reproducibility snapshot used by the later experiments.

### External benchmarks

Task 10 evaluates the methods on three benchmark datasets:

- **Inspec**
- **KDD**
- **SemEval2017**

The original benchmark archives are stored in `benchmarks/`. Consult [benchmarks/README.md](benchmarks/README.md) for dataset-specific source and preparation information.

### Evaluation metrics

- **Precision** measures the proportion of extracted keywords that match the reference keywords.
- **Recall** measures the proportion of reference keywords recovered by the extraction method.
- **F1-score** is the harmonic mean of precision and recall.
- **Precision–recall AUC** summarizes the precision–recall curve across the evaluated operating points.

The notebook defines the evaluation procedure, including how the variable number of author keywords is handled when comparing against a fixed-size list of extracted candidates. Refer to the implementation for the exact matching and aggregation details.

## External dependency: SEKE

[SEKE (Specialized Experts for Keyword Extraction)](https://github.com/matejMartinc/SEKE_keyword_extraction) is maintained in its own upstream repository. This project documents the integration and evaluation workflow rather than copying the upstream source code into this repository.

Keep the SEKE clone and its dedicated Conda environment separate from the main notebook environment. See [docs/SEKE_TRAINING.md](docs/SEKE_TRAINING.md) before running Tasks 8 and 10.

## Reproducibility notes and limitations

- Run notebook sections in sequence because later experiments reuse earlier variables and intermediate outputs.
- Skip the PubMed collection step when reproducing results from the committed `data/database.csv` snapshot.
- SEKE requires a separate upstream checkout and environment.
- Word2Vec-based experiments require the corresponding model resource.
- The reported results are specific to the included dataset snapshots, preprocessing, candidate-generation settings, and evaluation procedure.
- A method's performance can vary across datasets; the benchmark results should be interpreted separately rather than treated as a universal ranking.

## References

- [PubMed](https://pubmed.ncbi.nlm.nih.gov/) — biomedical literature search and records.
- [SEKE keyword extraction](https://github.com/matejMartinc/SEKE_keyword_extraction) — DeBERTa-based keyword extraction with mixture-of-experts routing.
- [KeywordExtractor-Datasets](https://github.com/INESCTEC/KeywordExtractor-Datasets) — source collection for keyword extraction benchmark datasets.

## Maintainer

Maintained by [Mozafar Hayaeian](https://github.com/Mozafar-hayaeian).

For questions, bug reports, or suggestions, please open a GitHub Issue in this repository.
