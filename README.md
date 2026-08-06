# LPACC 20-node normal scenario: completed data and working code

## Completed work

This package contains the data and scripts completed so far for the LPACC IoHT simulation workflow.

Completed dataset:
- Method: LPACC
- Network density: 20 nodes
- Scenario: normal
- Seeds: 01–30
- Status: completed and cleaned
- Metrics extracted: PDR, emergency PDR, end-to-end delay, throughput, packet loss ratio, control overhead, class-wise PDR, class-wise delay, class-wise packet loss, and deadline miss ratio

Metrics not included:
- Energy per delivered packet
- Priority-aware fairness index
- Network lifetime

These are not included because the present logs do not yet record energy traces, per-node service allocation, or node-depletion/lifetime events.

## Folder contents

data/
- LPACC_20_normal_seed01_30_all_runs.csv
- LPACC_20_normal_seed01_30_summary.csv
- LPACC_20_normal_seed01_30_class_summary.csv

code/
- fix_delay_from_cooja_log.py
- extract_log_dynamic.py
- process_lpacc_seed.sh
- combine_lpacc_20_seed01_30.py

latex/
- table8_lpacc_20node_30seed_final.tex
- table9_lpacc_20node_classwise_30seed_final.tex

## Commands used in workflow

For each seed after saving the Cooja log as:
results/logs/LPACC_20_normal_seedXX.log

Run:
./process_lpacc_seed.sh XX

For final 30-seed summary:
python3 combine_lpacc_20_seed01_30.py
