# Decision log

Short record of the main choices in the project and the evidence behind them. Used when writing the paper.

## 2026-12-14: Data source and idea
- Data source **C (FNSPID)**, idea **Distillation**: an LLM labels a few thousand headlines, a small fast model learns from those labels, and both are compared with FinBERT on hand labels, speed/cost and next-day returns.

## 2026-12-14: Subset (day-one decision)
- **Period:** all of 2009 to 2023, from both news files.
- **Text:** headlines only. Every row has a headline. Article text and summaries are missing for many rows.
- Raw files: `All_external.csv` 13,057,514 rows → 3,252,886 kept. `nasdaq_exteral_data.csv` 15,549,299 rows → 5,744,601 kept (rows with a ticker, a headline and a date in 2009 to 2023). Total 8,997,487 headlines, 8,552 tickers.

## 2026-12-14: Data problem: the ticker is often wrong
- Many headlines are market round-ups attached to many tickers ("Benzinga's Top Upgrades" 546 times, "Market Update: ..." etc.).
- Some top tickers are not companies: ETFs (QQQ, GLD, SLV, EWJ, ...), warrants, preferred shares, notes. Warrants/preferreds (e.g. BROGW, BPYPO) carry headlines about unrelated companies.
- Even for AAPL, most sampled headlines were not about Apple.

## 2026-12-14: Relevance filter
- Candidates: top 150 tickers by headline count, minus ETFs, warrants, preferred shares, notes, units, share classes and DOW (ambiguous with the index) → 96 companies.
- Rule: keep a headline if it **mentions the company** (the name, not case-sensitive, or the ticker in capitals. Tickers of 1 or 2 letters only count as "(KO)", "NYSE: KO", "$KO") **and** it is **not** assigned to 2+ tickers in the full data. Exact duplicates (same company, same headline) kept once.
- Result: 930,630 candidate headlines → 141,212 relevant (15%). Final sample: **50 companies with the most relevant headlines, 91,120 headlines.** AAPL, MSFT and GOOG fall out because most of their headlines are shared with other tickers.

## 2026-12-14: Validation of the relevance filter
- Hand check of 100 headlines (50 kept, 50 dropped, shuffled, filter decision hidden while labeling). Labeling rule for list-type headlines refined after the first pass (see `labeling_guidelines.md`).
- Kept: 44/50 about the company → **precision 0.88** (95% Wilson CI 0.76 to 0.94). Errors are ticker lists and options listings.
- Dropped: 10/50 about the company. Of dropped headlines that mention the company but are multi-ticker, 9/13 were relevant. Of those that do not mention it, 1/37.
- Population estimates (group sizes: kept 91,120, dropped but mentions the company and multi-ticker 55,815, dropped and no mention 190,235):
  - strict rule (chosen): precision 0.88, **recall ≈ 0.65**
  - loose rule (mention only): precision ≈ 0.81, recall ≈ 0.96
- **Decision: keep the strict rule.** Volume is not the constraint (91k headlines, the LLM labels only a few thousand). Noise in the sentiment signal is. Reported in the paper as a precision-recall trade-off.

## 2026-12-14/15: Samples and teacher
- Hand-label set: 300 headlines, 20 per year. Teacher set: 4,000 headlines, ~266 per year (2009: all 143 left), no overlap.
- Teacher: **Qwen2.5-7B-Instruct**, 4-bit (bitsandbytes nf4), free Colab T4, greedy decoding (temperature 0), JSON output with the labeling rules in the prompt. 4,300 headlines, 0 unparsed answers, **0.353 s per headline**.

## 2026-12-15: Hand labels
- Labeled by Romario following `labeling_guidelines.md`. Rules added during labeling for hard cases (priority rule for price moves, latest move wins, beat/miss/in line, results without comparison).
- AI assistance: after labeling, Claude compared every label with the written rules and flagged 48 rows that did not match. I reviewed each and made the final decision (36 rows changed). Both versions are kept (`hand_set_labeled_raw_v2.csv`, `hand_labels_final.csv`). Some options headlines were kept as about_company = 1 by my choice.
- Note: notebook 04 printed 15 example LLM labels, a few of them from the hand-label set, while labeling was in progress.
- Two titles were lost when editing in Google Sheets (ids 85905, 31180). Restored from `hand_set.csv` by id.
- Result: 279 of 300 random relevant headlines are about the company → **filter precision 0.93 on a random sample** (vs 0.88 on the stratified check). Sentiment: 146 neutral, 82 positive, 51 negative. Price_move: 32 yes.

## 2026-12-15: First results on the 279 hand-labeled headlines
- Qwen vs hand labels: accuracy 0.731, macro-F1 0.725, Cohen's kappa 0.58. Main error: Qwen gives positive/negative to headlines labeled neutral (49 of 146). price_move accuracy 0.914.
- Quick preview of students trained on the 4,000 Qwen labels (TF-IDF uni+bigrams): Naive Bayes acc 0.624 / macro-F1 0.575. Logistic regression acc 0.681 / macro-F1 0.662, ~0.00001 s per headline on a CPU.

## 2026-12-16: Full model comparison (279 hand labels)
| Model | Accuracy (95% CI) | Macro-F1 (95% CI) | Kappa | Seconds/headline |
|---|---|---|---|---|
| Qwen2.5-7B teacher | 0.731 (0.681 to 0.785) | 0.725 (0.672 to 0.778) | 0.580 | 0.353 (T4 GPU) |
| Student TF-IDF + LR (C=5, chosen by 5-fold CV on Qwen labels) | 0.681 (0.627 to 0.735) | 0.662 (0.600 to 0.720) | 0.489 | 0.00003 (CPU) |
| FinBERT (ProsusAI/finbert) | 0.753 (0.699 to 0.803) | 0.737 (0.678 to 0.791) | 0.578 | 0.00305 (T4 GPU) |
- FinBERT is best at the neutral class (126/146). Qwen gives polarity to many neutral headlines (49/146). Intervals overlap: Qwen and FinBERT are not clearly different on 279 headlines.

## 2026-12-16: Returns (abnormal = stock − equal-weighted 50-stock average, winsorised 0.5/99.5%, SE clustered by date)
- Timing: 99.8% of headlines have a date only. Three windows: same day (t0), next day (t0→t0+1), day after next (t0+1→t0+2).
- Sample A (4,300 Qwen-labeled, same headlines): next-day bp per unit score: Qwen 21.0 (t 3.9), student OOF 8.3 (t 1.4), FinBERT 29.9 (t 4.6). Day after next: all ≈ 0.
- Sample B (all 91,120): next day: student 8.8 (t 5.6), FinBERT 12.5 (t 7.2). Day after next ≈ 0.
- Split by price_move (student flag): next-day signal much larger for price-move headlines (student 32.6, FinBERT 39.1 bp) than for news headlines (8.4, 12.1 bp) → looks like short-term momentum / late reaction more than new information.

## 2026-12-16: Paired bootstrap (5,000 rounds, 279 hand labels)
- FinBERT − Qwen macro-F1: +0.011 (95% CI −0.060 to +0.082) → no clear difference.
- Student − Qwen macro-F1: −0.064 (95% CI −0.131 to +0.001) → student is worse in 97% of rounds. Borderline at the 5% level.
- Figures: fig1_quality_speed.png, fig2_returns_by_window.png (notebook 08).

## 2026-12-16: Paper
- Length about 6.5 normal pages without references (2 figures + 2 tables counted at 400 characters each). Limit is 15.
