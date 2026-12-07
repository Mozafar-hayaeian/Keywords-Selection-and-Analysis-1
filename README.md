# Keyword Selection and Analysis - Natural Language Processing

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

## Table of contents

- [Overview](#overview)
- [Key capabilities](#key-capabilities)
- [Getting started](#getting-started)
- [How to run the project (all 10 tasks)](#how-to-run-the-project-all-10-tasks)
- [SEKE training guide (Tasks 8 and 10)](docs/SEKE_TRAINING.md)
- [Methodology and experiments](#methodology-and-experiments)
  - [Extraction methods](#extraction-methods)
  - [Deep Learning: SEKE](#deep-learning-seke)
- [Experimental results](#experimental-results)
  - [PubMed results: Tasks 3–9](#pubmed-results-tasks-39)
  - [External benchmark results: Task 10](#external-benchmark-results-task-10)
  - [Precision–recall visualizations](#precisionrecall-visualizations)
- [Repository structure](#repository-structure)
- [Dataset and evaluation](#dataset-and-evaluation)
- [External dependency: SEKE](#external-dependency-seke)
- [Reproducibility notes and limitations](#reproducibility-notes-and-limitations)
- [References](#references)
- [Maintainer](#maintainer)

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

![SEKE PubMed training and evaluation output](docs/images/seke/seke-pubmed-training.png.png)

See [SEKE training instructions](docs/SEKE_TRAINING.md) for the experimental workflow.

## Experimental results

The tables below reproduce the numeric fields in the saved CSV files. Values are shown as stored in those files; no rounding or recalculation is applied in this README.

### PubMed results: Tasks 3–9

#### Tasks 3–6: baseline and title-aware filtering

| Task | Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC |
|---|---|---:|---:|---:|---:|---:|
| 3 | TF-IDF | 0.1049 | 0.2040 | 0.1366 | 0.1435 | 0.0352 |
| 3 | RAKE | 0.0282 | 0.0574 | 0.0372 | 0.0308 | 0.0016 |
| 3 | YAKE | 0.0841 | 0.1675 | 0.1103 | 0.0993 | 0.0177 |
| 3 | TextRank | 0.0759 | 0.1493 | 0.0990 | 0.0830 | 0.0120 |
| 4 | TF-IDF | 0.1070 | 0.2060 | 0.1389 | 0.1539 | 0.0407 |
| 4 | RAKE | 0.0547 | 0.1102 | 0.0720 | 0.0955 | 0.0206 |
| 4 | YAKE | 0.1138 | 0.2265 | 0.1493 | 0.1750 | 0.0622 |
| 4 | TextRank | 0.1011 | 0.2011 | 0.1326 | 0.1718 | 0.0534 |
| 5 | TF-IDF | 0.1049 | 0.2015 | 0.1359 | 0.1529 | 0.0406 |
| 5 | RAKE | 0.0539 | 0.1082 | 0.0709 | 0.0947 | 0.0194 |
| 5 | YAKE | 0.1127 | 0.2244 | 0.1479 | 0.1762 | 0.0632 |
| 5 | TextRank | 0.1001 | 0.1993 | 0.1312 | 0.1695 | 0.0512 |
| 6 | TF-IDF | 0.1117 | 0.2144 | 0.1447 | 0.1558 | 0.0429 |
| 6 | RAKE | 0.0560 | 0.1125 | 0.0737 | 0.0979 | 0.0209 |
| 6 | YAKE | 0.1166 | 0.2318 | 0.1529 | 0.1785 | 0.0655 |
| 6 | TextRank | 0.1049 | 0.2084 | 0.1375 | 0.1734 | 0.0535 |

#### Task 7: supervised ranking

| Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC |
|---|---:|---:|---:|---:|---:|
| TF-IDF | 0.1090 | 0.2177 | 0.1429 | 0.1445 | 0.0363 |
| RAKE | 0.0312 | 0.0627 | 0.0409 | 0.0331 | 0.0020 |
| YAKE | 0.0870 | 0.1746 | 0.1142 | 0.1071 | 0.0202 |
| TextRank | 0.0844 | 0.1696 | 0.1107 | 0.0968 | 0.0175 |
| YAKE + title Word2Vec | 0.1240 | 0.2491 | 0.1628 | 0.1916 | 0.0741 |
| Logistic Regression | 0.1615 | 0.3304 | 0.2140 | 0.2272 | 0.0890 |
| Gradient Boosting | 0.1805 | 0.3658 | 0.2383 | 0.2570 | 0.1251 |

#### Task 8: SEKE evaluation

Task 8 uses the same PubMed 80/20 split and test documents as Task 7. The baseline rows are therefore repeated for comparison; the SEKE row is the additional model evaluation.

| Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC | Keywords / doc |
|---|---:|---:|---:|---:|---:|---:|
| TF-IDF | 0.1090 | 0.2177 | 0.1429 | 0.1445 | 0.0363 | 10.00 |
| RAKE | 0.0312 | 0.0627 | 0.0409 | 0.0331 | 0.0020 | 10.00 |
| YAKE | 0.0870 | 0.1746 | 0.1142 | 0.1071 | 0.0202 | 10.00 |
| TextRank | 0.0844 | 0.1696 | 0.1107 | 0.0968 | 0.0175 | 10.00 |
| YAKE + title Word2Vec | 0.1240 | 0.2491 | 0.1628 | 0.1916 | 0.0741 | 10.00 |
| Logistic Regression | 0.1615 | 0.3304 | 0.2140 | 0.2272 | 0.0890 | 10.00 |
| Gradient Boosting | 0.1805 | 0.3658 | 0.2383 | 0.2570 | 0.1251 | 10.00 |
| SEKE (default config) | 0.2976 | 0.2716 | 0.2689 | 0.3173 | 0.1109 | 4.55 |

#### Task 9: embedding features and diversity re-ranking

Task 9 extends the Task 7 supervised ranker with Word2Vec-based document/title similarity features and a diversity-aware re-ranking step. The diversity penalty was selected using five-fold cross-validation on the training documents; the saved run selected a penalty of 0.1.

| Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC |
|---|---:|---:|---:|---:|---:|
| YAKE + title Word2Vec | 0.1240 | 0.2491 | 0.1628 | 0.1916 | 0.0741 |
| Task 7 features | 0.1805 | 0.3658 | 0.2383 | 0.2570 | 0.1251 |
| + embedding features | 0.1765 | 0.3564 | 0.2327 | 0.2569 | 0.1167 |
| + embeddings + diversity (penalty 0.1) | 0.1740 | 0.3515 | 0.2295 | 0.2598 | 0.1162 |

### External benchmark results: Task 10

Task 10 evaluates the methods on the held-out 20% test portion of Inspec, KDD, and SemEval2017. The tables report the saved Precision@10, Recall@10, F1@10, and PR-AUC values. Full CSV outputs, including average keywords per document and strict top-10 metrics, are linked below each table.

#### Inspec

| Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC | Keywords / doc | P@10 strict | F1@10 strict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| TF-IDF | 0.1357 | 0.1134 | 0.1167 | 0.1432 | 0.0195 | 10.00 | 0.1328 | 0.1156 |
| RAKE | 0.2168 | 0.1819 | 0.1873 | 0.2192 | 0.0395 | 9.90 | 0.2135 | 0.1855 |
| YAKE | 0.1999 | 0.1747 | 0.1762 | 0.2075 | 0.0487 | 10.00 | 0.1968 | 0.1749 |
| TextRank | 0.3020 | 0.2440 | 0.2563 | 0.3120 | 0.0849 | 9.82 | 0.2930 | 0.2521 |
| Logistic Regression | 0.3230 | 0.2688 | 0.2780 | 0.3369 | 0.1137 | 10.00 | 0.3230 | 0.2780 |
| Gradient Boosting | 0.3627 | 0.2993 | 0.3107 | 0.3809 | 0.1540 | 10.00 | 0.3628 | 0.3107 |
| Task 9 variant | 0.3605 | 0.2993 | 0.3097 | 0.3806 | 0.1576 | 10.00 | 0.3605 | 0.3097 |
| SEKE | 0.5104 | 0.3301 | 0.3862 | 0.5146 | 0.2077 | 8.30 | 0.4213 | 0.3517 |

[Full Inspec metrics](results/metrics_task10_Inspec.csv)

#### KDD

| Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC | Keywords / doc | P@10 strict | F1@10 strict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| TF-IDF | 0.0803 | 0.2078 | 0.1127 | 0.1019 | 0.0194 | 9.97 | 0.0795 | 0.1118 |
| RAKE | 0.1018 | 0.0978 | 0.0833 | 0.0933 | 0.0098 | 5.52 | 0.0351 | 0.0497 |
| YAKE | 0.0749 | 0.1926 | 0.1048 | 0.0860 | 0.0149 | 9.99 | 0.0742 | 0.1040 |
| TextRank | 0.0956 | 0.1459 | 0.1047 | 0.1157 | 0.0212 | 6.11 | 0.0536 | 0.0762 |
| Logistic Regression | 0.0980 | 0.2542 | 0.1376 | 0.1731 | 0.0465 | 10.00 | 0.0980 | 0.1376 |
| Gradient Boosting | 0.1086 | 0.2869 | 0.1526 | 0.2057 | 0.0854 | 10.00 | 0.1086 | 0.1526 |
| Task 9 variant | 0.1079 | 0.2869 | 0.1521 | 0.2110 | 0.0831 | 10.00 | 0.1079 | 0.1521 |
| SEKE | 0.2289 | 0.0982 | 0.1275 | 0.2323 | 0.0257 | 1.38 | 0.0364 | 0.0517 |

[Full KDD metrics](results/metrics_task10_kdd.csv)

#### SemEval2017

| Method | P@10 | R@10 | F1@10 | R-precision | PR-AUC | Keywords / doc | P@10 strict | F1@10 strict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| TF-IDF | 0.2170 | 0.1326 | 0.1575 | 0.2167 | 0.0376 | 10.00 | 0.2121 | 0.1564 |
| RAKE | 0.2360 | 0.1551 | 0.1799 | 0.2327 | 0.0342 | 10.00 | 0.2343 | 0.1795 |
| YAKE | 0.2397 | 0.1555 | 0.1816 | 0.2365 | 0.0378 | 10.00 | 0.2374 | 0.1811 |
| TextRank | 0.3364 | 0.2183 | 0.2552 | 0.3418 | 0.0739 | 10.00 | 0.3323 | 0.2539 |
| Logistic Regression | 0.3667 | 0.2362 | 0.2767 | 0.3663 | 0.1108 | 10.00 | 0.3667 | 0.2767 |
| Gradient Boosting | 0.3960 | 0.2573 | 0.3005 | 0.4005 | 0.1319 | 10.00 | 0.3960 | 0.3005 |
| Task 9 variant | 0.3980 | 0.2605 | 0.3022 | 0.4012 | 0.1334 | 10.00 | 0.3980 | 0.3022 |
| SEKE | 0.5235 | 0.3407 | 0.3971 | 0.5360 | 0.2373 | 9.97 | 0.5212 | 0.3963 |

[Full SemEval2017 metrics](results/metrics_task10_SemEval2017.csv)

#### Cross-dataset summary

The following table reproduces the cross-dataset comparison in Table IX of the report. The PubMed column refers to the 200-document test split used in Tasks 7–9.

| Method | Inspec F1@10 | Inspec PR-AUC | KDD F1@10 | KDD PR-AUC | SemEval2017 F1@10 | SemEval2017 PR-AUC | PubMed F1@10 |
|---|---:|---:|---:|---:|---:|---:|---:|
| TF-IDF | 0.1167 | 0.0195 | 0.1127 | 0.0194 | 0.1575 | 0.0376 | 0.1429 |
| RAKE | 0.1873 | 0.0395 | 0.0833 | 0.0098 | 0.1799 | 0.0342 | 0.0409 |
| YAKE | 0.1762 | 0.0487 | 0.1048 | 0.0149 | 0.1816 | 0.0378 | 0.1142 |
| TextRank | 0.2563 | 0.0849 | 0.1047 | 0.0212 | 0.2552 | 0.0739 | 0.1107 |
| Logistic Regression | 0.2780 | 0.1137 | 0.1376 | 0.0465 | 0.2767 | 0.1108 | 0.2140 |
| Gradient Boosting | 0.3107 | 0.1540 | 0.1526 | 0.0854 | 0.3005 | 0.1319 | 0.2383 |
| Task 9 variant | 0.3097 | 0.1576 | 0.1521 | 0.0831 | 0.3022 | 0.1334 | 0.2295 |
| SEKE | 0.3862 (8.30) | 0.2077 | 0.1275 (1.38) | 0.0257 | 0.3971 (9.97) | 0.2373 | 0.2689 (4.55) |

For SEKE, the number in parentheses beside F1@10 is the average number of predicted keywords per document (keywords/doc), as reported in the dataset-specific tables.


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
        │   └── seke-pubmed-training.png.png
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

**Need to run the assignment?** Start with [How to run the project (all 10 tasks)](#how-to-run-the-project-all-10-tasks). For the separate SEKE setup required by Tasks 8 and 10, open the [SEKE training guide](docs/SEKE_TRAINING.md).

### Requirements

- Python 3.10 for the main notebook environment
- pip
- Jupyter Notebook
- The packages listed in `requirements.txt`

SEKE training uses a separate Conda environment. In the setup used for this project, the main notebook environment is Python 3.10 and the SEKE training environment is Python 3.14. The two environments are separate; check the active interpreter with `python --version` after activating each environment. Word2Vec experiments also require the model resource described in the notebook.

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

## How to run the project (all 10 tasks)

The main experiments are implemented as cells in the project notebook. Run the notebook in order because later tasks reuse functions, variables, and generated columns from earlier tasks. The numbered guide below explains what each task does and where separate setup is required.

### Before running

1. Clone the repository and install the dependencies as described in [Getting started](#getting-started).
2. Open the notebook from the repository root.
3. Keep the committed data/database.csv if you want to reproduce the saved PubMed results. **Task 1 overwrites this file**, so skip Task 1 when reproducing the current results.
4. If Task 2 reports a missing NLTK resource, run the optional NLTK setup cell near the top of the notebook once, then continue.

### Task-by-task execution guide

| Task | What it does | How to run |
|---|---|---|
| **1. PubMed data collection** | Collects up to 1,000 English biomedical records with titles, abstracts, and author keywords, then saves data/database.csv. | Run the Task 1 cell only to create a new dataset. It overwrites the existing CSV and may change every downstream result. |
| **2. Baseline keyword extraction** | Applies TF-IDF, RAKE, YAKE, and TextRank and stores the extracted keyword columns in the PubMed CSV. | Run the Task 2 cell after Task 1, or use the committed CSV if reproducing the saved experiment snapshot. |
| **3. Baseline evaluation** | Calculates Precision@10, Recall@10, F1@10, R-precision, and PR-AUC against author keywords. | Run the Task 3 evaluation cell after Task 2. |
| **4. Fuzzy title matching** | Ranks up to 20 candidates from each baseline method by fuzzy similarity to the paper title and keeps up to 10. | Run the Task 4 cell after Task 3. |
| **5. WordNet semantic matching** | Uses WordNet-based semantic similarity between candidates and title tokens. | Run the optional WordNet resource setup only if needed, then run the Task 5 cell after Task 4. |
| **6. Word2Vec title matching** | Ranks candidates using Word2Vec cosine similarity to title tokens. | Ensure models/pubmed2018_w2v_200D.bin is available, then run the Task 6 cell after Tasks 4 and 5. |
| **7. Supervised keyword ranking** | Trains Logistic Regression and Gradient Boosting using candidate-level features and author keywords as labels; reserves 20% of documents for testing. | Run the Task 7 cell after Task 4 and the preceding feature/extractor cells. The split uses test_size=0.2 and random_state=42. |
| **8. SEKE on PubMed** | Prepares the Task 7-compatible split, trains the external SEKE DeBERTa/Mixture-of-Experts model, and evaluates its predictions. | Run Task 8, step 1 in the main notebook; follow the dedicated [SEKE training guide](docs/SEKE_TRAINING.md) to preprocess and train the model in its separate Conda environment; then return to the notebook and run Task 8, step 3. |
| **9. Extended supervised ranking** | Adds Word2Vec embedding features to the Task 7 ranker and evaluates diversity-aware re-ranking. | Run the Task 9 cell after Tasks 4, 6, and 7. It selects the diversity penalty using five-fold cross-validation on training documents. |
| **10. External benchmark evaluation** | Evaluates the extractors, supervised rankers, Task 9 variant, and separately trained SEKE models on Inspec, KDD, and SemEval2017. | Follow the three Task 10 steps below. For SEKE preprocessing, training, the helper script, and expected output files, follow the [Task 10 instructions in the SEKE training guide](docs/SEKE_TRAINING.md#task-10-inspec-kdd-and-semeval2017). |

### Task 10: benchmark execution order

1. Put the original Inspec.zip, kdd.zip, and SemEval2017.zip archives in benchmarks/. Do not manually extract them.
2. Run **Task 10, step 1** in the notebook. It creates processed tables in data/benchmarks/ and the train/test JSONL files for SEKE.
3. Run **Task 10, step 2** to generate TF-IDF, RAKE, YAKE, and TextRank predictions for each benchmark.
4. Activate the separate `seke` Conda environment and follow [the SEKE Task 10 training instructions](docs/SEKE_TRAINING.md#task-10-inspec-kdd-and-semeval2017) to run `docs/run_seke_task10.bat` from the SEKE repository location.
5. Return to the main notebook and run **Task 10, step 3**. It evaluates all available methods and writes one metrics CSV and one precision–recall plot per dataset, plus a combined summary CSV.

### Important reproduction notes

- The notebook cells are stateful: execute the required earlier cells before running a later task.
- Task 8 and Task 10 SEKE training are performed in the separate upstream SEKE checkout, not in the main notebook environment.
- Task 10 requires the original benchmark ZIP files in benchmarks/; it does not download them automatically.
- If the SEKE result files are missing, the corresponding SEKE row is skipped by the evaluation cell.
- See the [SEKE training guide](docs/SEKE_TRAINING.md) for the separate Conda environment, preprocessing commands, training commands, expected output filenames, and Task 10 helper script.

## Dataset and evaluation

### Dataset overview

The following dataset summary uses the same document counts, train/test splits, and dataset statistics as Table I in the report.

| Dataset | Domain | Documents | Train / Test | Words / doc | Keywords / doc | Keywords in text |
|---|---|---:|---:|---:|---:|---:|
| PubMed | Biomedical | 1,000 | 800 / 200 | — | 5.21 | 67.3% |
| Inspec | Computer science | 2,000 | 1,600 / 400 | 124 | 13.47 | 61.8% |
| KDD | Computer science | 755 | 604 / 151 | 74 | 4.07 | 36.1% |
| SemEval2017 | physics / CS / materials | 493 | 394 / 99 | 169 | 16.78 | 99.8% |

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
- **F1-score** is reported using the evaluation implementation in the notebook.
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

## References

- [PubMed](https://pubmed.ncbi.nlm.nih.gov/) — biomedical literature search and records.
- [SEKE keyword extraction](https://github.com/matejMartinc/SEKE_keyword_extraction) — DeBERTa-based keyword extraction with mixture-of-experts routing.
- [KeywordExtractor-Datasets](https://github.com/INESCTEC/KeywordExtractor-Datasets) — source collection for keyword extraction benchmark datasets.

## Maintainer

Maintained by [Mozafar Hayaeian](https://github.com/Mozafar-hayaeian).

For questions, bug reports, or suggestions, please open a GitHub Issue in this repository.
