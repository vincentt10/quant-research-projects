# do sharp market falls arrive at random or in clusters?

## question

are sharp market falls independent, or do they tend to cluster?

## data

- **ticker:** `ech` (ishares msci chile etf), used as a proxy for chilean equities.
- **period:** 2010-01-05 to 2025-12-31.
- **observations:** 4,023 daily log-returns.
- **event:** daily log-return below -2%.
- **events:** 298 (7.4% of trading days).

## main findings

- The variance-to-mean ratio of 21-day event counts was **1.87**, versus a shuffled mean of **0.92**.
- The permutation test gave **p = 0.001** (1,000 permutations).
- Another sharp fall occurred within five trading days after an event **43.3%** of the time, compared with an independence benchmark of **31.9%**.

These results are evidence against a simple model of independent trading days with a constant probability of a sharp fall. They do not explain the cause of clustering or predict future market direction.

## methodology

The notebook uses 21-trading-day event counts, waiting times, a permutation test, post-event probabilities, and robustness checks across three fall thresholds and samples with and without 2020.

## limitations

`ech` is not the ipsa index and is priced in us dollars, so currency movements can affect its returns. The analysis also assumes a constant event probability under the null model; changes in volatility or market regimes may contribute to the observed clustering. Five-day post-event windows can overlap.

## reproducibility

Install the dependencies and run the notebook:

```bash
pip install -r requirements.txt
jupyter lab
```

Open `clustered-falls.ipynb` and run the cells from top to bottom. An internet connection is required to download data from yahoo finance.

## reference

casella, g. and berger, r. l. (2002). *statistical inference* (2nd ed.), sections 1.3, 3.2, and 3.3.
