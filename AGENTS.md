# AGENTS.md

Guidance for coding agents working in this repository.

## What this repo is

A small dataset of registration fees for major software engineering conferences (ICSME, ASE, ICSE, FSE), plus a Jupyter notebook that plots the trends. There is no library code and no test suite.

## Files

- `se_prices.csv`: the dataset. This is where most changes happen.
- `se_prices.ipynb`: reads the CSV and renders the two charts with plotnine.
- `se_prices_reg.png`, `se_prices_stu.png`: generated charts, committed to the repo and shown in the README.
- `pyproject.toml`, `uv.lock`: dependencies, managed with uv (Python >= 3.13).

## Data format

`se_prices.csv` has the header `conference,year,early_regular,early_student`.

- `conference` is one of `ICSME`, `ASE`, `ICSE`, `FSE`. Use these exact names.
- Rows are grouped by conference (in the order above) and sorted by year inside each group. Insert new rows in the right place, do not append them at the end of the file.
- Fees are integers in euros.
- Missing values are written `NA`.

## Recording rules

These come from the README methodology. Follow them when adding or fixing a fee:

- Record the fee for the full conference, for an IEEE or ACM non-member, with early registration.
- If authors can present virtually, record the virtual registration fee instead.
- Convert to euros using the exchange rate on the day of the commit that adds the value, and round to an integer.
- Mention the source (registration page URL) and the exchange rate used in the commit message or PR description when possible.

## Regenerating the charts

After changing the data, rerun the notebook so the PNGs stay in sync:

```bash
uv run --with nbconvert jupyter nbconvert --to notebook --execute --inplace se_prices.ipynb
```

The notebook shows the last 10 years (`LIMIT`) and fixes the y axis at 0 to 2000 €. If a new fee exceeds that range, raise the limit in `plot_fees`.

Do not use `pip install`. Run everything through `uv`.

## Commits

Use Conventional Commits, matching the existing history, for example:

- `feat: add 2026 conference prices and update figures`
- `feat: add 2011 price data for ICSME`
- `fix: ...` for corrections to existing values or the notebook

Commit the CSV, the regenerated PNGs and the executed notebook together.

`uv.lock` is committed for reproducibility. Whenever `pyproject.toml` changes, run `uv lock` and commit the updated lockfile in the same commit. `uv lock --check` tells you whether it is in sync.
