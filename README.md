# Predicting Delta-Hedged Option Returns

A replication and extension of two papers on what predicts the returns of delta-hedged equity options:

- Cao and Han (2013, *Journal of Financial Economics*): calls on high idiosyncratic-volatility (IVOL) stocks earn lower delta-hedged returns.
- Zhan, Han, Cao and Tong (2022, *Review of Financial Studies*): ten firm characteristics (cash, profitability, issuance, price, analyst dispersion and others) predict the returns to writing delta-hedged calls.

Course project for FNCE 2370 (Wharton, Fall 2026), with Aneesh Banerjee, Rachel Guhathakurta, Shreya Srinivasan and Ven Yenuganti. Slides: [`FNCE_2370_presentation.pdf`](FNCE_2370_presentation.pdf).

## Main finding

We run every test on two samples:

- **Tradable.** Uses only information available on the trade date.
- **As-published.** Also applies the papers' filters at the exit date: the option must still have a valid quote, a positive bid, a mid price of at least $1/8, and (for Zhan) moneyness S/K within [0.8, 1.2].

Those exit filters look into the future. They drop about 25% of option-months, and the dropped ones have large losses: −8.6% a month for zero-bid exits and −10.1% for moneyness exits. They also drop more from the decile the strategy is long than from the decile it is short: survival is 67% in decile 10 vs 80% in decile 1. Across the ten characteristics, the survival gap correlates 0.83 with the size of the as-published spread.

| | Tradable | As-published | Paper |
|---|---|---|---|
| Mean writer return, Zhan (per month) | 0.55% (t 3.26) | 3.27% | 3.50% |
| Average 10−1 spread across the ten characteristics | −0.16% (0 of 10 significant) | 1.77% (9 of 10) | 1.56% |
| IVOL quintile 5−1, equal-weighted | 0.73% (t 3.49) | 1.17% | about 1.4% |

The as-published sample reproduces the papers. In the tradable sample the ten characteristics do not predict returns. The IVOL effect survives. It sits in small stocks and does not survive trading costs.

## Hypotheses and results

H1 to H4b replicate the papers. H5 to H7 are our own hypotheses. All of them, with their tests and decision rules, were fixed in `docs/RESEARCH_DESIGN.md` before we looked at real results. Section 8 of that file logs every later change.

| | Hypothesis | Result |
|---|---|---|
| H1 | Delta-hedged option returns are negative on average | Writers earn 0.55%/month (t 3.26). Cao-Han long calls average −0.19% (t −1.15), weaker than the paper's −0.81%. |
| H2 | Higher IVOL means lower hedged call returns | Supported. The Fama-MacBeth slope is −0.022 (t −7.84) vs −0.041 in the paper. The value-weighted spread is 0.29% (t 1.31). |
| H3 | Ten characteristics predict returns | Tradable: 0 of 10. As-published: 9 of 10, with ZS (Altman Z-score) the one that fails. Robustness checks (double sorts, puts, hold to expiry, costs) agree. |
| H4 | Stock factors don't explain the spreads, option factors do | As-published, the average absolute alpha goes from 1.84% raw to 1.83% after FF5 + momentum and to 0.36% after the IVOL and illiquidity option factors (paper: 0.34%). Not testable on the tradable sample, where there is no spread to explain. |
| H4b | Economic channels explain part of it | MAX5 (lottery demand) absorbs 42% of the slopes, VRP 6%, vol-of-vol 2%, all three together 64%. |
| H5 | Predictability decays after publication | No decay: the IVOL spread goes from 0.73% to 1.07%. Low power, though: the minimum detectable effect is about 0.71%. |
| H6 | An ML combination beats single signals out of sample, net of costs | Partially supported. Ridge has an IC of 0.09 and a gross Sharpe of 1.04, vs 0.23 for the median single trait. Net of costs it loses 0.38%/month. IVOL alone has the highest IC (0.16). |
| H7 | Predictability is concentrated in small stocks | Supported. The IVOL 5−1 spread is 1.63% in small stocks, 0.58% in mid, 0.14% in large and −0.02% in the top 50. Small minus large has t 8.53. |

## How the code is organized

Each step is one script. Nothing after the procedure gate (step 3) runs unless it passes.

| Step | File | What it does |
|---|---|---|
| Design | `docs/RESEARCH_DESIGN.md` | Question, what each paper does, hypotheses H1 to H7 with tests and verdict rules, deviation log |
| Data | `step0_extract_wrds.py` | Pulls OptionMetrics, CRSP, Compustat and IBES from WRDS into `data/raw/` (resumable) |
| Option panel | `step1_build_option_panel.py` | Picks one call and one put per stock-month, applies the filters (attrition logged), computes delta-hedged returns |
| Characteristics | `step2_build_characteristics.py` | The ten Zhan characteristics, IVOL, controls, channel variables |
| Procedure gate | `step0_make_synthetic.py`, `step3_procedure_checks.py` | Simulated Black-Scholes worlds run through the real return code, synthetic data with planted effects, data sanity checks, replication gates. Any FAIL stops the pipeline. |
| Tests | `step4_test_hypotheses.py` | One table per hypothesis: Newey-West t-stats, Benjamini-Hochberg FDR, Fama-MacBeth, factor alphas, out-of-sample ML, decay tests |
| Results | `step5_communicate.py` | Assigns verdicts with the pre-set rules and writes `RESULTS.md` |
| Figures | `step6_figures.py` | 25 charts comparing tradable, as-published and the papers (blue = tradable, orange = as-published, gray = paper) |
| Diagnostics | `diag_selection.py`, `diag_returns.py`, `diag_exit_reasons.py` | Contract selection, return distributions vs the papers, why options fail the exit filters |

Shared settings (sample windows, filters, paper targets) live in `config.py`. Library code is in `lib/`:

- `options.py`: filters and the return engine
- `chars.py`: characteristics
- `stats.py`: Newey-West, Fama-MacBeth, sorts, FDR
- `factors.py`: stock factors
- `bs.py`: Black-Scholes

## Run it

```bash
pip install -r requirements.txt

# 1. Check the procedure on synthetic data (about a minute, no WRDS needed)
python run_all.py --synthetic          # -> output_synth/RESULTS.md

# 2. Real data (needs a WRDS account with OptionMetrics)
python step0_extract_wrds.py --user YOUR_WRDS_ID --check   # confirms tables and columns exist
python step0_extract_wrds.py --user YOUR_WRDS_ID           # pulls into data/raw
python run_all.py                                          # -> output_real/ and output_real_as_published/
```

`run_all.py` runs both samples and the figures. If a step fails, fix it and resume with `--from-step N`. If WRDS has no five-factor table, download `F-F_Research_Data_5_Factors_2x3.csv` from Ken French's data library into `data/raw/`.

**Data.** The WRDS data is licensed and is not in this repo. `output_real/` and `output_real_as_published/` hold only aggregate tables and figures.

## Return definitions

All returns are decimals per holding period. Positions are entered at month-end t.

| Column | Meaning | Source |
|---|---|---|
| `w_bh_m` | Writer of the delta-neutral call, held to month-end t+1 with no rebalancing: (W1 − W0)/\|W0\|, W = Δ0·S − O | Zhan |
| `w_bh_x` | Same, held to expiry (exit value = intrinsic value) | Zhan |
| `l_dh_m` | Long option, delta re-hedged daily, financed at the risk-free rate (Eq. 1), divided by \|Δ0·S0 − O0\| | Cao-Han |
| `l_dh_x` | Same, held to expiry | Cao-Han |
| `w_dh_m` | −`l_dh_m`, the writer's side; headline for H2, H5 and H7 | |
| `w_dhc_m` | Cao-Han Table 8 compounded H_{n+1}/H_n; used only winsorized (see deviation log) | Cao-Han |
| `cu_bh_*` | Quoted half-spreads paid at entry and exit ÷ \|W0\|. Net return = gross − k·cu − sc, with k = effective ÷ quoted spread | |
| `sc_bh_*`, `sc_dh_m` | Stock cost of the delta hedge (5 bp per $ traded) ÷ \|W0\|: entry and exit for buy-and-hold, every daily re-hedge for `dh` | |

Delta is the Black-Scholes delta from the option's own implied vol, as in Cao-Han. A zero bid is marked at ask/2 rather than dropped, because dropping it would remove exactly the paths with large moves.
