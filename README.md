# Should a hedge fund pay for LLM news sentiment?

Exam project for DS821 News and Market Sentiment Analytics, University of Southern Denmark, December 2026.

The project compares three ways to score the sentiment of news headlines about Nasdaq stocks:

- **Teacher:** Qwen2.5-7B-Instruct, an open LLM.
- **Student:** TF-IDF with logistic regression, trained only on the teacher's labels (distillation).
- **FinBERT:** a financial sentiment model, ready to use.

Each model is checked against hand labels and against next-day stock returns. Speed is measured too.

## Main results

| Model | Macro-F1 vs hand labels | Seconds per headline |
| --- | --- | --- |
| FinBERT | 0.737 | 0.003 (T4 GPU) |
| Qwen2.5-7B (teacher) | 0.725 | 0.353 (T4 GPU) |
| Student | 0.662 | 0.00003 (CPU) |

FinBERT is as good as the LLM and about 100 times faster. The return signal fades within one to two days. The full results are in the paper.

## How to run

The notebooks run in order on free Google Colab. They read and write files in a Google Drive folder (`MyDrive/NMSA_exam/data`).

| Notebook | What it does | Runtime |
| --- | --- | --- |
| `01_download_and_filter` | Downloads FNSPID and keeps headlines from 2009 to 2023 that have a ticker | CPU |
| `02_relevance_filter` | Keeps headlines that are about the company and picks the 50 companies | CPU |
| `03_samples` | Draws the hand label set (300) and the teacher set (4,000) | CPU |
| `04_llm_teacher` | Qwen2.5-7B labels the headlines | T4 GPU |
| `05_finbert` | FinBERT scores all 91,120 headlines | T4 GPU |
| `06_student` | Trains and tests the student | CPU |
| `07_returns` | Links sentiment to abnormal returns | CPU |
| `08_figures` | Figures, tables and the paired bootstrap | CPU |

To start from notebook 03 without downloading FNSPID, copy the `data/` folder of this repository to the Drive folder. It has everything notebooks 03 to 08 need, including the price files.

## Folders

- `notebooks/` the eight notebooks.
- `docs/labeling_guidelines.md` the rules used for the hand labels.
- `docs/decision_log.md` every main decision with the numbers behind it.
- `data/` all data files in one folder, as the notebooks expect:
  - `news_relevant_top50.csv` the 91,120 relevant headlines.
  - `hand_set.csv`, `teacher_set.csv` the two samples.
  - `filter_check_*.csv` the hand check of the relevance filter.
  - `hand_set_labeled_raw_v2.csv`, `hand_labels_final.csv` the hand labels, raw and corrected.
  - `llm_labels.csv`, `finbert_all.csv`, `student_all.csv`, `student_oof_4300.csv` the model outputs.
  - `prices/` daily prices for the 50 companies, from FNSPID.
- `results/` tables and figures used in the paper.

## Data and licence

The news and prices come from FNSPID (Dong, Fan and Peng, 2024), shared under CC BY-NC 4.0. The files in `data/` are a filtered subset and are shared for non-commercial use only, under the same licence.

## Use of AI tools

Generative AI (Claude) was used for parts of the code and for checking the hand labels against the written rules. All decisions and labels were made by the author.
