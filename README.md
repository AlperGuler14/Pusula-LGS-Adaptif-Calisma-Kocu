# Pusula — LGS Adaptive Study Coach (YBS437 Final Submission)

Weekly study planner for 8th-grade LGS students: diagnose weak subjects → plan → update after a mock exam → parent summary.
**Synthetic data only. No real student data.**

## Links
| What | Where |
|---|---|
| Hosted app (Vercel) | https://pusula-lgs-web-two.vercel.app/ (free server sleeps; first load up to ~1 min, refresh if an error appears) |
| Backup deployment (Render) | https://pusula-lgs.onrender.com |
| Colab notebook | https://colab.research.google.com/drive/1OPR2kmo4nk3byJkmDhI2MXSKBzbS10kl?usp=sharing |
| Source code | https://github.com/AlperGuler14/Pusula-LGS-Adaptif-Calisma-Kocu/blob/main/LGS_Web_Kaynak_Kodlari%20.zip |
| Recorded backup demo | https://onedrive.live.com/?photosData=%2Fshare%2FEC0F41FEA13F71BA%21sf8602935e4c341708616b0f038e077ef%3Fithint%3Dvideo%26e%3D2VsPKR%26migratedtospo%3Dtrue&cid=EC0F41FEA13F71BA&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3YvYy9lYzBmNDFmZWExM2Y3MWJhL0lRQTFLV0Q0dy1Sd1FZWVdzUEE0NEhmdkFXVmY2bGU3YnZ2ZkhKYWdDWHNjQlkwP2U9MlZzUEtS&view=8|

## Option A — Colab (recommended, no installation)
1. Open the notebook link, **Runtime → Run all**.
2. The notebook rebuilds the embedded dataset (1,000 records, SEED = 42, SHA-256 checked), trains six XGBoost classifiers and the Ridge regressor, prints every result table, runs the 5 unit tests and starts the Flask app (a temporary `trycloudflare` link is printed).
3. Last cell: `error_taxonomy_cell.py` prints the error taxonomy, failure cases, threshold sensitivity and hours shifted.

## Option B — Local
Requirements: Python 3.10+.
```bash
git clone <GITHUB_REPO_LINK> pusula && cd pusula
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install flask flask-cors numpy pandas scikit-learn xgboost   # use requirements.txt if the repo has one
python app.py                                          # replace with the actual Flask entry file
# open http://127.0.0.1:5000
```
Run the tests: `python -m pytest -q` (5 tests should pass; adapt to the repo's test command).

## API
`POST /api/analyze` — body: student index (0–29), weekly hours (0–15, optional), six subject nets (optional, updated mock exam).
Invalid, NaN or out-of-range input returns HTTP 400 with a message.

## Repository layout (edit to match)
- `notebook/` — Colab notebook (data generation, models, evaluation, tests)
- `api/` — Flask API, scheduler, plan validator
- `web/` — interface (six views)
- `docs/` — final report, data documentation, slides

## Known limits
Synthetic data; label–rule coupling; hand-set live-update weights; no database or login; free servers sleep.
