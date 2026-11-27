<div align="center">

![SMS Spam Classification — Classical NLP, carefully compared](docs/assets/cover.svg)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Classical_ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Dataset](https://img.shields.io/badge/Dataset-UCI_SMS_Spam-0F766E?style=flat-square)](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jahidbappi/sms-spam-classification/blob/main/NLP_Midterm.ipynb)

**A comparative study of preprocessing, text representations, and classifiers for SMS spam filtering.**

[Explore the notebook](NLP_Midterm.ipynb) · [View all results](results/model_comparison.csv) · [Read the report](docs/project-report.docx) · [Reproduce the study](docs/REPRODUCIBILITY.md)

</div>

## Overview

How far can classical NLP go on short, noisy text? This project compares four preprocessing variants, sparse count and TF-IDF features, and averaged word embeddings on the UCI SMS Spam Collection. Models and hyperparameters are selected using validation macro-F1, followed by evaluation on a held-out test split.

Developed for **Natural Language Processing (CSC4233), Section A, Group 11**, at **American International University-Bangladesh**.

| Selected configuration | Validation macro-F1 | Test macro-F1 | Test accuracy |
| :--- | :---: | :---: | :---: |
| **Bag of Words + Logistic Regression** | **0.9819** | **0.9844** | **99.28%** |

The selected model makes **6 errors among 837 test messages**: 2 legitimate messages flagged as spam and 4 spam messages missed. Scores above come from the notebook's saved run; this repository preparation did not retrain the models.

## What the project covers

- **Exploratory analysis:** class imbalance, message lengths, and frequent words before and after preprocessing.
- **Preprocessing ablation:** stop-word handling, Porter stemming, and WordNet lemmatization, with semantic placeholders for URLs, email addresses, money, phone numbers, and other numbers.
- **Representations:** Bag of Words, unigram TF-IDF, unigram + bigram TF-IDF, and averaged 100-dimensional embeddings.
- **Classifiers:** majority baseline, Multinomial Naive Bayes, Logistic Regression, Linear SVM, plus Gaussian Naive Bayes and an MLP on embeddings.
- **Interpretability:** Naive Bayes feature log-probability ratios and a qualitative review of 22 pooled error cases.
- **Inference:** a `predict_sms()` utility for trying new English messages after training.

## Experimental design

| Split | Messages | Ham | Spam |
| :--- | ---: | ---: | ---: |
| Training | 3,901 | 3,378 | 523 |
| Validation | 836 | 724 | 112 |
| Test | 837 | 725 | 112 |
| **Total** | **5,574** | **4,827** | **747** |

The split is stratified at **70 / 15 / 15**, using seed **42**. Vectorizers and embeddings are fitted on training data. Validation results select the preprocessing and hyperparameters; all frozen configurations are then evaluated on the test set. Macro-F1 gives both classes equal weight despite the **86.6% ham / 13.4% spam** imbalance.

```mermaid
flowchart TD
    A["SMS corpus"] --> B["Stratified train / validation / test split"]
    B --> C["Normalize and tokenize"]
    C --> D["BoW and TF-IDF"]
    C --> E["Averaged embeddings"]
    D --> F["Train classifiers; select on validation"]
    E --> F
    F --> G["Evaluate frozen models on test"]
```

## Results at a glance

| Representation | Classifier | Validation macro-F1 | Test accuracy | Test macro-F1 |
| :--- | :--- | ---: | ---: | ---: |
| Majority baseline | DummyClassifier | 0.4641 | 86.62% | 0.4641 |
| BoW | Multinomial Naive Bayes | 0.9720 | 98.21% | 0.9621 |
| **BoW** | **Logistic Regression — selected** | **0.9819** | **99.28%** | **0.9844** |
| BoW | Linear SVM | 0.9816 | 99.40% | 0.9870 |
| TF-IDF unigrams | Linear SVM | 0.9767 | 99.40% | 0.9871 |
| TF-IDF unigrams + bigrams | Linear SVM | 0.9794 | 99.28% | 0.9845 |
| Averaged Word2Vec | Linear SVM | 0.9625 | 98.69% | 0.9713 |
| Averaged Word2Vec | MLP (optional) | 0.9742 | 98.81% | 0.9742 |

Linear SVM achieves slightly higher test scores, while BoW + Logistic Regression remains the validation-selected model. See the [complete 14-configuration comparison](results/model_comparison.csv) for precision, recall, and tuned settings, or [summary.json](results/summary.json) for machine-readable results.

<div align="center">

<img src="figures/fig4_confusion_matrix.png" alt="Selected model confusion matrix: 723 ham correct, 2 false positives, 4 false negatives, and 108 spam correct" width="620">

</div>

<details>
<summary><strong>Explore the analysis figures</strong></summary>

| Analysis | Figure |
| :--- | :--- |
| Class balance | [Class distribution](figures/fig1_class_distribution.png) |
| Message lengths | [Word and character length profiles](figures/fig2_document_length_stats.png) |
| Preprocessing effects | [Frequent words before and after cleaning](figures/fig3_top_words_before_after.png) |
| Model interpretation | [Most informative Naive Bayes features](figures/fig5_informative_features_nb.png) |

The supplied figures are retained from the original experiment. Figure 1 has a stale title count; the verified CSV and tables above contain 5,574 messages.

</details>

## Run the notebook

### Google Colab

Use the **Open in Colab** badge, then choose **Runtime → Run all**. The notebook installs its Colab dependencies and attempts to download the dataset and NLTK corpora. For the bundled CSV fallback on Colab, upload `dataset/sms_spam_collection.csv` at the same relative path or clone this repository into the runtime.

### Local setup

Python **3.12** is recommended to match the saved notebook's Python version. Dependency files specify minimum versions rather than a fully locked environment.

```bash
git clone https://github.com/jahidbappi/sms-spam-classification.git
cd sms-spam-classification
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-notebook.txt
python -m pip install -r requirements-word2vec.txt
python -m jupyterlab
```

On Windows, use `python -m venv .venv` and `.venv\Scripts\Activate.ps1` in PowerShell. Open `NLP_Midterm.ipynb`, select the environment's Python kernel, and run all cells from the repository root.

Installing `requirements-word2vec.txt` enables gensim skip-gram, the backend recorded in the saved notebook. Without it, the notebook uses a **shifted PPMI + truncated SVD fallback**, which is a different embedding algorithm and produces different scores.

For a fresh executed copy from the terminal:

```bash
python -m jupyter nbconvert --to notebook --execute NLP_Midterm.ipynb \
  --output NLP_Midterm.executed.ipynb --ExecutePreprocessor.timeout=1800
```

The first run needs internet access for NLTK resources. The dataset loader tries UCI, then a public mirror, then the bundled CSV. Mirror variants can differ in row count; verify the printed dataset and split totals before comparing results.

### Try your own messages

After running the notebook, add a cell:

```python
predict_sms([
    "You have won a cash prize! Claim your reward now.",
    "Hey, are we meeting at the library at 4pm?",
])
```

The utility returns the input, cleaned tokens, and predicted ham/spam label.

## Repository guide

| Path | Contents |
| :--- | :--- |
| [`NLP_Midterm.ipynb`](NLP_Midterm.ipynb) | End-to-end experiment with saved outputs and predictions |
| [`dataset/`](dataset/) | Bundled CSV and dataset attribution |
| [`figures/`](figures/) | Five figures from the supplied project |
| [`results/`](results/) | Comparison CSV and structured saved-run summary |
| [`docs/`](docs/) | Submitted report, reproduction notes, and cover artwork |
| `requirements*.txt` | Core, notebook, and optional Word2Vec dependencies |

## Limitations and reproducibility

The corpus is English-only and historical. It contains **5,171 unique message texts across 5,574 rows**. The original row-level split does not deduplicate or group identical messages, so repeated messages can cross splits and inflate performance. The reported metrics describe this original protocol.

The Word2Vec fallback, dependency versions, and dataset download source can change a rerun. The submitted report also contains earlier embedding results and some inconsistent counts; the README and exported tables follow the supplied notebook. See [REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md) for the reconciliation and suggested follow-up experiments.

## Team and attribution

| Contributor | Context |
| :--- | :--- |
| **Md. Jahidul Islam** ([jahidbappi](https://github.com/jahidbappi)) | Group 11 project contributor and repository maintainer |
| **Shaibal Sarkar Dip** | Group 11 project contributor |
| **Md. Moynul Islam Mahi** | Group 11 project contributor |

The submitted report credits all three members with contributions across the project. This repository presents that shared coursework. The supplied archive identifies [Dip3904/Nlp_midterm](https://github.com/Dip3904/Nlp_midterm) as its original Git remote.

**Dataset:** Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection*. UCI Machine Learning Repository. [doi:10.24432/C5CC84](https://doi.org/10.24432/C5CC84). Distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [dataset attribution](dataset/README.md). The source project did not include a code license; this repository does not assign a new license to the team's work.
