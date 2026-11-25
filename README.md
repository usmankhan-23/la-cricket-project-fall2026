# Linear Algebra Fall 2026 Project: Cricket Analytics

**VARIANT = 5** (Men's T20Is, 2024 to Jan 2025)
**SEED = 157**

Roll numbers: **i250592** and **i250565** (S = 250592 + 250565 = 501157, VARIANT = S mod 8, SEED = S mod 1000)

## Contents

| File | What it is |
|---|---|
| `part_A.ipynb` | Part A (Tasks A1 to A6): least-squares score predictor (normal equations, our own Modified Gram-Schmidt QR, our own gradient descent), comparison with scikit-learn and the TV projection, diagnostics |
| `part_B.ipynb` | Part B (Tasks B1 to B6): Rayleigh quotient, our own power iteration / RQI / deflation, PCA, Fisher LDA with our own triangular solvers, spectral partitioning (Fiedler vector), vector search |
| `report.pdf` | The written report (LaTeX source: `report.tex`) |
| `figures/` | Every figure produced by the notebooks (PNG), plus two result tables (CSV) |
| `requirements.txt` | Python libraries used |

## How to run

1. **Get the data.** The data pack (`data/`) is **not included** in this repository or the zip. Place the course data pack next to the notebooks so that these files exist:
   ```
   data/variant_5/innings.csv
   data/variant_5/batters.csv
   ```
2. **Install the libraries** (Python 3.10 or newer):
   ```
   pip install -r requirements.txt
   pip install jupyter
   ```
3. **Run the notebooks** top to bottom, either in Jupyter (`jupyter notebook`, then *Run All*) or from the command line:
   ```
   jupyter nbconvert --to notebook --execute part_A.ipynb --output part_A.ipynb
   jupyter nbconvert --to notebook --execute part_B.ipynb --output part_B.ipynb
   ```
   Each notebook runs in a few seconds. The figures are written to `figures/`. All randomness uses `SEED = 157`, so the results are reproducible.
4. **Rebuild the report** (optional, needs LaTeX): `pdflatex report.tex` (run it twice for references).

## Notes

* "Manual means manual": inside our implementations we only use matrix products, transposes, norms, `np.linalg.solve` and `np.linalg.cholesky`. Functions such as `np.linalg.eigh`, `qr`, `svd` and scikit-learn estimators appear only in clearly marked verification cells, or where the handout allows them (singular values / condition numbers in Part A, λ_min / λ_max in B1, the connectivity check in B5).
* Data source: [Cricsheet](https://cricsheet.org) (Open Data Commons Attribution License), via the course data pack.
