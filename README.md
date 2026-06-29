# DAI Mission — Group Z

**Data & AI in Economics — TU Dortmund (Prof. Dr. Peter N. Posch, Kira Schönhütte)**

Forecasting Financial Market Volatility: integrating machine learning, causal
inference, and latent Markov regimes across the DAX, S&P 500, and FTSE 100.

## Team
- Ahmed Farag Elsayed Farag (Lead)
- Mohamed Samy Mahmoud Mubarak Elgabry
- Ali Mohamed Ali Elsayed Elasfar

## What this project does
We forecast **forward 21-day realized volatility** for three global indices
(2015–2026) through three complementary lenses:
- **Supervised** — XGBoost vs a GARCH(1,1) baseline and a naive random walk, under
  strict walk-forward validation and a Diebold–Mariano significance test.
- **Unsupervised** — a Gaussian Hidden Markov Model that discovers latent
  Calm / Normal / Crisis regimes (used as a forecaster feature and an error stratifier).
- **Causal** — DoWhy isolates the causal leverage effect of a negative price shock on
  future volatility, with refutation tests.

## Repository contents
| File | Description |
|------|-------------|
| `group_z_proposal.ipynb` | The final notebook (proposal + results), fully executed with all outputs/plots visible. |
| `requirements.txt` | Pinned package versions (Python 3.11) for reproducibility. |
| `presentation_group_z.pdf` | Presentation slides (PDF). |
| `data/*_close.csv` | Cached adjusted-close prices for the three indices (2.6 MB total, well under GitHub's 100 MB limit). |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook group_z_proposal.ipynb   # Restart & Run All
```
Market data is loaded from the cached `data/*_close.csv` files; if they are absent,
the notebook downloads them automatically via the `yfinance` API at run time. All
randomness is seeded and the out-of-sample evaluation is strictly walk-forward, so
running top-to-bottom regenerates every result.
