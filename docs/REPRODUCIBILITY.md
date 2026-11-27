# Reproduction notes

## Evidence used for the repository

The uploaded project contains an executed notebook, a CSV, five PNG figures, and a Word report. The saved notebook outputs are the source for `results/model_comparison.csv`, `results/summary.json`, and the README scores. The results exports were parsed from those outputs, not produced by a new training run.

Only notebook Markdown headings and display metadata were changed for publication. All code cells and recorded outputs remain as supplied. The report and original PNGs are retained unchanged.

## Reconciled differences

| Item | Supplied material | Repository interpretation |
| :--- | :--- | :--- |
| Dataset size | Some figure text says 5,572; CSV and loader output have 5,574 | 5,574 rows: 4,827 ham and 747 spam |
| Test size | A printed confusion-matrix sentence says 836 | 837, confirmed by the split table and matrix sum |
| Embedding algorithm | Report describes the PPMI/SVD fallback; notebook prints gensim skip-gram | The exported scores follow the notebook's gensim run |
| Embedding scores | Original README and report contain a different set of embedding results | Use the notebook comparison table; do not combine the two runs |
| Error review | Report discusses 19 cases; notebook inspects 22 pooled cases | 22 reviewed cases, including all six errors of the selected model |
| File names | Original README references a renamed notebook, a missing runner, and a missing JSON export | Instructions now reference real files; result exports are added from saved output |
| Python version | Report and notebook list different versions | Notebook records Python 3.12.10; no exact lock file was supplied |

## Data and evaluation protocol

- Seed: 42. Train / validation / test: 3,901 / 836 / 837.
- Stratification preserves the ham/spam proportion approximately.
- Preprocessing is selected on validation macro-F1; vectorizers and embeddings are fit on training messages.
- Hyperparameters are selected on validation, and the frozen models are evaluated on test.
- The winning validation configuration is BoW + Logistic Regression (`C=10`, `max_features=3000`, balanced class weights).
- The confusion matrix is `[[723, 2], [4, 108]]`, with actual labels on rows and predicted labels on columns, ordered ham, spam.
- The optional embedding fallback factorizes a shifted positive PMI matrix. It is not a trained skip-gram neural network, despite its historical backend label in the notebook.

## Duplicate-message caveat

The bundled CSV has 5,574 rows but 5,171 distinct message texts. The notebook splits rows without deduplicating or grouping identical texts. Overlap of repeated messages between train and evaluation splits can make these metrics optimistic. Preserve these scores as the original experiment; a stronger follow-up should group by normalized text before splitting and report the new split and scores separately.

## Environment and runtime

The requirements describe minimum dependencies, not a tested exact lock. Install the notebook dependencies and optional gensim dependency as shown in the README. In Colab the setup cell installs gensim automatically. Without a working gensim installation, the broad exception handler silently switches to PPMI/SVD; always inspect the printed backend.

The notebook downloads NLTK stopwords, WordNet, and OMW into `.nltk_data/`. These resources and the virtual environment are deliberately excluded from version control. Run from the repository root so relative CSV and figure paths resolve correctly.

The dataset acquisition order is UCI, a public GitHub mirror, then the bundled CSV. A source with a different number of rows changes the split and results. For an exact-data rerun, explicitly load the bundled CSV in a separate copy and verify its SHA-256 against `results/summary.json`.

Setting `PYTHONHASHSEED` inside an already running interpreter does not retroactively seed its hash function. For stricter reproducibility, set it to `42` before launching Python/Jupyter, keep gensim at `workers=1`, and record all dependency and BLAS versions. The ablation sorts rounded mean scores; stemming and lemmatization tie at the displayed precision, so use an explicit tie-break rule in any follow-up rather than assuming a meaningful margin.

## Publication changes

Repository packaging and documentation were prepared with AI assistance. Changes include the README, cover, dependency guidance, data attribution, machine-readable exports, and notebook navigation. The supplied training code, recorded experiment results, report, and figures were not rewritten. The report's AI-use statement describes the submitted coursework, before this repository preparation.

## Useful next experiments

1. Deduplicate or group messages before splitting and compare with the original row-level split.
2. Add character n-gram TF-IDF to handle slang and fused words.
3. Repeat evaluation across seeds and add uncertainty intervals.
4. Compare gensim skip-gram and PPMI/SVD explicitly as separate representations.
5. Evaluate on newer messages and a separately sourced Bangla/Banglish corpus.
