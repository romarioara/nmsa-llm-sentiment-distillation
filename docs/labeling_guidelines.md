# Labeling guidelines

These rules are used to hand-label headlines.
Hand labels are **only used for evaluation**, never for training.

## 0. Relevance check (`about_company`: 1 / 0)

Used to check the relevance filter (notebook 02).

- **1** if the headline **says something about the company**: an event, a result, a decision, an analyst action, or an opinion about the company or its stock. The company may share the headline with other companies, as long as the headline says something about it ("Starbucks, McDonald's lead restaurant stocks higher").
- **0** if the headline is about another company, the market in general, or only **lists** the company without saying anything about it: ticker lists ("Dow Movers: MRK, CRM", "Technology Sector Update: SQ, QCOM, AAPL..."), options listings ("Interesting DPZ Put And Call Options"), ETF flow notices.

*Rule added after a first pass over 100 headlines showed inconsistent labels for list-type headlines. The rule was then applied to all 100 rows (10 labels changed, and both versions are kept in `data/`).*

## Sentiment labels

Each relevant headline gets two labels.

## 1. Sentiment (`positive` / `neutral` / `negative`)

Label the headline **from the viewpoint of an investor in the stock**: is this good news, bad news or neither for the company's share price? This follows the annotation principle of the Financial PhraseBank (Malo et al., 2014), which FinBERT is trained on, so the labels are comparable across models.

| Rule | Label | Example |
|---|---|---|
| Announcement of a scheduled event with no outcome | neutral | "Apple to report Q3 earnings on Tuesday" |
| Analyst downgrade / lower price target | negative | "Analyst downgrades Tesla to Hold" |
| Analyst upgrade / higher price target | positive | "Analyst upgrades Tesla to Buy" |
| Headline reports that the share price fell, even if it also mentions good news | negative | "Amazon shares fall despite record sales" |
| Headline reports that the share price rose, even if it also mentions bad news | positive | "PG&E pops 33% after-hours" |

| Results better than analyst estimates (beat), or guidance raised | positive | "Starbucks Raises 2019 Earnings Guidance; Q2 Profit Beats Estimates" |
| Results worse than estimates (miss), or guidance lowered | negative | "Texas Instruments Lowers Q4 EPS Guidance" |
| Results reported without any comparison (no estimate, no change) | neutral | "VMWare (VMW) Posts Q3 EPS of 9 cents" |
| Results equal to estimates (in line) | neutral | "eBay Reports Q3 EPS $0.55 vs $0.55 Est; Revenues $3.4B vs $3.40B Est" |

**Priority rule:** if the headline reports that the share price moved, the direction of the move decides the label, even if the headline also contains other information pointing the other way (e.g. "Tesla shares are trading lower after Cowen maintained an underperform rating despite raising the price target" → negative). If the headline reports moves in both directions, the **latest** move decides (e.g. "Tesla shares are trading higher ... UPDATE: Shares have reversed and are now trading lower" → negative).

*More rules will be added as unclear cases come up during labeling.*

## 2. Price-move flag (`price_move`: yes / no)

`yes` if the main content of the headline is a **price movement that has already happened** (e.g. "Why X shares are trading lower today", "Stocks moving in after-hours"), and not new information about the company.

Purpose: such headlines restate information that is already in the price. In the return analysis we check whether the sentiment signal comes from genuine news or only from headlines that repeat past price moves.

## Reference
Malo, P., Sinha, A., Korhonen, P., Wallenius, J., & Takala, P. (2014). Good debt or bad debt: Detecting semantic orientations in economic texts. *Journal of the Association for Information Science and Technology*, 65(4), 782–796.
