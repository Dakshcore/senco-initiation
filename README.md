# Senco Gold (NSE: SENCO): initiating coverage

**Buy, target ₹449, against ₹317.40 on 1 October 2026.** Rating set on 10 October 2026.

[Read the 10-page report (PDF)](report/build/senco_initiation.pdf)

![Value per share by method, against the price and the target](report/fig/football.png)

## The argument

- **The price sits below management's own plan.** On management's growth path and an 11% WACC, ₹317.40 implies a 7.64% EBITDA margin. Management guides to 7.5–7.8%. Senco trades at 7.5x FY26 EV/EBITDA; the peer median is 23.4x.
- **The cash problem is real.** Operating cash flow was negative every year from FY22 to FY26, ₹1,182 crore in total. Closing inventory went from 143 days in FY21 to 229 in FY26.
- **Management delivers on revenue, less so on stores.** Of 60 guidance statements that could be scored, 39 were met or beaten. Revenue growth was met 15 times out of 16, showroom additions 5 out of 13.
- **The target comes from peer multiples.** It puts the lowest peer multiples on FY26 revenue at management's sustainable margin. Free cash flow is negative through FY31 in all three cases, so the DCF is used for the reverse DCF and the sensitivity grid, not for the target.

## How it is built

| Part | What it does |
|---|---|
| `senco/financials.py` | Loads FY21 to FY26 accounts and checks that every year ties out |
| `senco/guidance.py`, `senco/delivery.py` | 186 guidance statements from 13 earnings calls, each with a page-checked quote, scored against what was reported |
| `senco/model.py`, `senco/cases.py` | Forecast to FY31 for bear, base, bull and management cases, with a source for every driver |
| `senco/dcf.py`, `senco/montecarlo.py` | FCFF DCF, reverse DCF, WACC and terminal-growth grid, Monte Carlo |
| `senco/comps.py` | Peer multiples from [jewellery-peer-comps](https://github.com/Dakshcore/jewellery-peer-comps) |
| `senco/report.py` | Fills every model figure in the report from the run; its check fails on any typed number without a citation |

[docs/scripts.md](docs/scripts.md) describes each script in detail.

## Run it

The Screener.in export and the call transcripts belong to third parties and are not in this repo. Every step below, including the tests, needs them:

1. Save the Screener.in consolidated export as `data/raw/screener/SENCO.xlsx`.
2. Download the transcripts listed in `data/transcripts/sources.csv` to `data/transcripts/`.

```
pip install -r requirements.txt
python -m senco.transcripts
python -m senco.financials
python -m unittest -v
python -m senco.guidance check
python -m senco.delivery
python -m senco.model data/assumptions/management.csv
python -m senco.dcf data/assumptions/management.csv
python -m senco.comps
python -m senco.cases draft
python -m senco.cases
python -m senco.montecarlo
python -m senco.report
python -m senco.report check
```

Student research for education only; not investment advice.
