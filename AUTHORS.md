# Authors and provenance

## Author

**Dip** — [github.com/Moz8ha8rul](https://github.com/Moz8ha8rul)

Canonical repository: [github.com/Moz8ha8rul/Credit-Default-Solution](https://github.com/Moz8ha8rul/Credit-Default-Solution)

## What this project is

LenDen is a cost-aware, fairness-checked loan screening SaaS built around a credit-default
risk model: an ML package (`src/credit_risk/`), a multi-tenant FastAPI backend (`api/`,
`src/lenden/`), a four-role Flutter app (`mobile/`), research notebooks (`notebooks/`),
trained model artifacts (`artifacts/`), and 33 pytest tests (`tests/`).

Educational project on a public **synthetic** dataset — not a lending decision system.

## Data and third-party credits

- Dataset: [`nikhil1e9/loan-default`](https://www.kaggle.com/datasets/nikhil1e9/loan-default)
  on Kaggle (synthetic). `data/Loan_default.csv` is intentionally ignored by `.gitignore`;
  the trained artifacts are included so the API runs without the dataset.
- Built with Python, scikit-learn, FastAPI, Flutter, PostgreSQL/SQLite, and Render/Supabase
  for deployment (see `DEPLOY.md`).

## Verifying authorship of the commits

Commits in this repository are authored by `Dip <339086512+Moz8ha8rul@users.noreply.github.com>`,
the GitHub-linked no-reply address for [@Moz8ha8rul](https://github.com/Moz8ha8rul), so they
appear on the account's contribution graph.

SSH-signed commits use the Ed25519 key with fingerprint:

```
SHA256:i6Co9zp2xMgPGy8pYhXaXtNG4SP4uFBii+cI7e10M7U
```

That public key is registered in [GitHub SSH keys](https://github.com/settings/keys)
(key ID `174469256`). GitHub displays a green **Verified** badge on signed commits,
cryptographically proving they were produced by the owner of the key. Locally you can check
a signature with:

```bash
git log --show-signature -1
```
