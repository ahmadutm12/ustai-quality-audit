# ustai-quality-audit

Replication package for **"Label Construction and Source Leakage in Automated User-Story Quality Prediction: An Empirical Audit on UStAI"**
(Butt, Mustafa, Badshah, Kamal, Alobaedy).

The package audits the quality label of a thesis experiment on the UStAI dataset, builds corrected label variants
(L0–L3), and evaluates classical classifiers under row-level (S0) and source-grouped (S1–S3) splits with nested tuning,
cluster-bootstrap intervals and paired tests. Every number in the paper is produced by the scripts below.

## Setup
```
conda env create -f environment.yml      # or: python -m venv .venv && pip install -r requirements.txt
conda activate ustai-nlp
python data/download.py                  # fetches pinned UStAI files and checks SHA-256
```

## Reproduce everything
```
bash scripts/run_all.sh          # Linux/macOS      (Windows: powershell -File scripts/run_all.ps1)
```
or step by step:

| Step | Command | Outputs | Measured runtime* |
|---|---|---|---|
| 1 Audit | `python scripts/01_audit.py` | results/audit/T1–T12, DATA_CARD inputs, data/processed/labels.csv | 3 s (embeddings cached) / ~17 min (first run, CPU) |
| 2 Splits & labels | `python scripts/02_make_splits.py` | data/processed/targets.csv, splits.csv | 7 s |
| 3 Classical models | `python scripts/03_run_classical.py --block A` (then B, C, D; `WORKER=k/n` env var parallelises) | results/predictions/classical_*.csv.gz, results/tuning | ~35 min with 4 workers |
| 4 Transformers (not run in the paper) | `python scripts/04_run_transformers.py --model roberta-base --label L1 --split S1` | results/predictions/transformer_runs | GPU recommended |
| 5 Analyses | `python scripts/05_analysis.py --parts a,b,c,d` and `python scripts/05b_error_agreement.py` | ablation_*.csv.gz, results/analysis | ~30 min |
| 6 Tables & statistics | `python scripts/06_make_tables.py` | results/tables/*.csv | ~4 min |
| 7 Figures | `python scripts/07_make_figures.py` | results/figures/fig1–fig4 | 10 s |
| 8 LLM-annotator condition | `python llm_annotator/p2_analysis.py` | llm_annotator/tables/T1–T6, llm_annotator/figures/Fig_llm_agreement.png | ~40 s |

*Measured on the authors' machine: 8 CPU cores, no GPU, Windows, Python 3.11.18.
Tests: `pytest -q tests` (18 tests: label function, split grouping, metrics/statistics).

## Paper element → producing script

| Paper element | Script | File |
|---|---|---|
| Table 1 (ECSER mapping) | — (design; configs/*.yaml) | — |
| Table 2 (label variants) | 02_make_splits.py, 01_audit.py | data/processed/targets.csv; results/audit/T2_label_distributions.csv |
| Table 3 (models, grids) | 03_run_classical.py | configs/classical.yaml; results/tuning/ |
| Table 4 (L0 audit) | 01_audit.py | results/audit/T1_L0_verification.csv, T3, T4 |
| Table 5 (H1 leakage) | 06_make_tables.py | results/tables/H1_leakage_S0_vs_S1.csv |
| Table 6 (S1 results) | 06_make_tables.py | results/tables/T_summary_all.csv |
| Table 7 (H2 label) | 06_make_tables.py | results/tables/H2_label_definition_S1.csv |
| Table 8 (per-class L1) | 06_make_tables.py | results/tables/T_summary_all.csv |
| Table 9 (H3 model) | 06_make_tables.py | results/tables/H3_model_vs_reference_S1.csv |
| Table A1 (data card) | 01_audit.py | results/audit/DATA_CARD.md |
| Table E1 (L3) | 06_make_tables.py | results/tables/T_L3_per_criterion.csv |
| Table E2 (ablations, learning curve) | 05_analysis.py → 06_make_tables.py | results/tables/T_ablation_*.csv |
| Tables E3a/E3b (errors) | 05_analysis.py (part d), 05b_error_agreement.py | results/tables/T_error_*.csv |
| Fig. 1 | 07_make_figures.py | results/figures/fig1_label_audit.png |
| Fig. 2 | 07_make_figures.py | results/figures/fig2_split_by_label.png |
| Fig. 3 | 07_make_figures.py | results/figures/fig3_per_criterion.png |
| Fig. 4 | 07_make_figures.py | results/figures/fig4_learning_curve.png |

| Table 10 (LLM annotator vs UStAI) | llm_annotator/p2_analysis.py | llm_annotator/tables/T1_llm_vs_ustai_per_criterion.csv |
| Fig. 5 | llm_annotator/p2_analysis.py | llm_annotator/figures/Fig_llm_agreement.png |

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Library: label construction, splits, features, models, evaluation, statistics, plots |
| `scripts/` | Numbered pipeline, `run_all.sh` / `run_all.ps1` |
| `configs/` | Pre-specified design (`phase2.yaml`) and per-stage configuration |
| `tests/` | 18 unit tests (label function, split grouping, metrics, statistics) |
| `data/download.py` | Fetches the pinned UStAI revision and verifies SHA-256 |
| `data/processed/` | Derived label variants, per-criterion targets, split assignments, group map |
| `data/raw_provenance.json` | Revisions, commit hashes, byte sizes and checksums of the upstream files |
| `results/audit/` | Label-audit tables T1–T12, nearest-neighbour cosines, data card, audit log |
| `results/predictions/` | Row-level out-of-fold predictions per model × label × split × fold × seed |
| `results/tables/`, `results/analysis/` | Every table and statistic reported in the paper |
| `results/figures/` | Figures 1–4 |
| `results/tuning/`, `results/logs/` | Selected hyper-parameters and run logs |
| `results/superseded_run1/` | Archived, unreported first classical run (kept for transparency) |
| `llm_annotator/` | LLM-annotator condition: per-item verdicts, agreement tables T1–T6, Fig. 5, provenance check |
| `human_validation_materials/` | Sampling manifest, annotation guideline, blank workbooks, adjudication sheet, consent form |
| `docs/` | Data card, Phase-1 audit report, statistics appendix |
| `DEVIATIONS.md` | Methods change log against the pre-specified design |

## Two things to read before reusing anything

1. **`llm_annotator/` is a model condition, not a human reference.** The verdicts there were produced by a
   large-language-model annotator. Agreement with UStAI is poor for most criteria and zero for conflict-freeness.
   `llm_annotator/PROVENANCE_CHECK.md` records how the files were checked. Do not use them as ground truth.
2. **The human validation study has not been run.** `human_validation_materials/` holds everything needed to run it
   (sampling with seed 2026, guideline v0.9, two independent annotator workbooks, adjudication sheet), but no human
   annotations exist yet. Statements in the paper about which criteria are well annotated rest on the dataset
   authors' reported agreement.

## Determinism
Seeds are fixed in configs (splits 42; RF 0–2; stratified baseline 0–2; bootstrap 42). Classical models are
deterministic given the seed; the RBF-SVM uses a precomputed Gram matrix (verified identical to scikit-learn's RBF SVC).
The transformer script sets the seed before model construction and enables `torch.use_deterministic_algorithms`.

## Deviations
`DEVIATIONS.md` lists every change to the pre-registered design (`configs/phase2.yaml`), including the transformer
conditions that were **not run**. `results/superseded_run1/` holds the archived, unreported first classical run.

## Licence
Code: MIT (see LICENSE). Data: UStAI is distributed under Apache-2.0 by its authors (Yamani, Baslyman & Ahmed, 2025);
raw data are not committed — use `data/download.py`. Derived files in data/processed and results contain story text
and are redistributed under the dataset licence with attribution.

## Citation

If you use this package, please cite the paper and the archived software release:

```bibtex
@software{butt_ustai_quality_audit_2026,
  author  = {Butt, Ayesha and Mustafa, Ahmad and Badshah, Afzal and Kamal, Shahid and Alobaedy, Mustafa Muwafak},
  title   = {ustai-quality-audit: replication package for an empirical audit of user-story quality prediction on UStAI},
  version = {1.1.0},
  year    = {2026},
  doi     = {10.5281/zenodo.XXXXXXX},
  url     = {https://github.com/ORGANISATION/ustai-quality-audit}
}
```
Replace the DOI and URL once the Zenodo deposition and the GitHub repository exist, here and in `CITATION.cff`,
`.zenodo.json` and the paper's data availability statement.

The dataset must be cited separately: Yamani A, Baslyman M, Ahmed M (2025) Leveraging LLMs for User Stories in AI
Systems: UStAI Dataset. PROMISE 2025. https://doi.org/10.1145/3727582.3728689
