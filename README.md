# LPACC-IoHT Reproducibility Repository

This repository contains the available LPACC and baseline processing code, clean 20-node/30-seed datasets, seed-01 scalability raw logs, descriptive summaries, and data-driven figure scripts.

## Reproduce the six figures

```bash
python3 -m pip install -r requirements.txt
python3 analysis-scripts/plot_all_six_from_repository_data.py
```

Generated figures are written to `figures/`.

## Repository contents

- `analysis-scripts/`: raw-log parser and figure-generation scripts.
- `scalability-logs/`: seed-01 logs for RPL, GTCCF, OHCA, NGECC, and LPACC at 20, 40, 60, 80, and 100 nodes.
- `datasets/`: clean 20-node LPACC aggregates, per-seed results, baseline summaries, four-protocol descriptive comparison, and parsed scalability results.
- `experiments/lpacc-20node-30seed-clean/`: clean processing package, scripts, tables, and data.
- `figures/`: figures regenerated from repository data/logs.
- `figures/reference-uploaded/`: exact figure images supplied during repository preparation for visual comparison.

## Interpretation limits

The 20--100-node scalability results use seed 01 only and are exploratory diagnostics, not repeated-seed scalability evidence. The GTCCF, OHCA-NUM, NGECC-derived, and LPACC mechanism-level summaries reflect protocol-dependent realised loads and must not be interpreted as an equal-offered-load ranking.

The legacy uploaded plotting script is preserved only for provenance. Use `plot_all_six_from_repository_data.py` for the data-driven workflow.

## Large archives

Large raw-result archives are supplied separately as release assets rather than duplicated in the normal source tree.
