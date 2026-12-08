# SEC Insider Filing Delays

How often do corporate insiders report their trades late? This project uses the SEC's raw **Q3 2026 Insider Transactions Data Sets** to measure how often Form 4 filings miss the two-business-day reporting deadline, and how that differs by trade type, insider role, trading-plan status and month.

**Tools:** Python · pandas · NumPy · Matplotlib · seaborn · Jupyter

## Key findings

- **3.36%** of 30,047 purchase and sale transactions (from 12,721 filings across 2,825 companies) were **potentially reported late**. The median filing lag was exactly **2 business days**, right at the deadline.
- **Purchases were flagged about 7× more often than sales** (11.65% vs. 1.70%).
- **Overall rates hid reversals inside subgroups.** Officers had the lowest late rate overall (2.67%) but the highest rate on purchases (16.44%), because most officer trades are punctual sales.
- **Trading-plan trades were rarely late overall** (0.65% vs. 6.26%), but plan-indicated purchases reversed the pattern. All 35 of those late purchases came from a single company.
- **July looked like the worst month** (4.76%), but it became the best (1.41%) once old catch-up filings were excluded and only trades executed in Q3 were kept.
- **The SEC's self-reported timeliness field marked none of these rows as late.** 1,008 of the 1,009 calculated late flags were blank in the source data, so relying on the filer-reported field would have missed them.

![Late rate by trade type](images/purchases_vs_sales.png)

*"Potentially late" means flagged by my calculated deadline. It is not a confirmed legal violation, because deadline exceptions and filer footnotes exist.*

## Approach

1. **Loaded three SEC tables** (`SUBMISSION`, `REPORTINGOWNER`, `NONDERIV_TRANS`) directly from the quarterly ZIP, reading every column as text so identifiers kept their leading zeros.
2. **Inspected every field** before cleaning: key uniqueness, duplicates, value counts, date parsing failures, log-scale boxplots and missing values.
3. **Filtered** to original Form 4 filings and purchase/sale codes (59,885 → 30,049 rows), excluding amendments, Forms 3 and 5, and other transaction types.
4. **Prevented double counting:** 995 filings listed 2–10 owners, so I aggregated owners to one row per filing before joining. Merges used `validate="many_to_one"` and `indicator=`, with row-count and key-uniqueness checks.
5. **Built the deadline:** I wrote my own federal holiday calendar (including the weekend "observed" rule) and calculated deadlines and lags with NumPy's vectorized `busday_offset` and `busday_count`. I spot-checked the results around the July 4 and Labor Day holidays.
6. **Cleaned with documented judgment calls:** removed 2 rows with impossible dates, kept real multi-year catch-up filings, and set 11 implausible prices (over $10,000/share) to missing with a flag rather than deleting the rows.
7. **Analyzed** with grouped rates, subgroup splits, filtering and cross-tabulation.

## Repository structure

```
├── notebooks/
│   ├── 01_data_cleaning.ipynb       # inspection, cleaning, deadline calculation, data dictionary
│   └── 02_executive_summary.ipynb   # six analyses, findings and conclusions
├── data/
│   └── insider_transactions_clean.csv   # cleaned output (30,047 × 39)
└── images/                          # charts used in this README
```

## Reproduce it

1. Download the **2026 Q3** archive from the [SEC Insider Transactions Data Sets page](https://www.sec.gov/data-research/sec-markets-data/insider-transactions-data-sets) and save it as `data/2026q3_form345.zip`. The raw ZIP isn't included in this repo.
2. Run `notebooks/01_data_cleaning.ipynb`. It writes `data/insider_transactions_clean.csv`.
3. Run `notebooks/02_executive_summary.ipynb`.

Field definitions are in the [SEC readme](https://www.sec.gov/files/insider_transactions_readme.pdf) and in the data dictionary at the end of each notebook.

## Limitations

- One quarter of filings, organized by **filing** date, so some trades are years old and Q3 trades filed after the quarter ended aren't included.
- Descriptive only: no significance tests, and rows within the same filing or company aren't independent.
- The deadline depends on my assumptions (holiday calendar, a deemed-date screen, two removed rows) and doesn't cover every exception the SEC allows.
- SEC data is published as filed, so it can contain filer errors.

## Next steps

- Add statistical tests and a logistic regression on trade type, role and plan status.
- Repeat across more quarters, including later archives for trades near quarter-end.
- Unit-test the deadline logic and review source filings and footnotes for the longest delays.
