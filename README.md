# Part2_RFM_Segmentation

RFM segmentation analysis for the D2C Customer Churn Capstone. This folder contains the notebook, data exports, and a short retention strategy writeup produced during Part 2 of the project.

## Project overview

This analysis performs RFM (Recency, Frequency, Monetary) segmentation to identify customer groups for targeted retention strategies. The goals are to:

- Identify high-value and at-risk customer segments.
- Produce an actionable segment summary for marketing and retention teams.
- Export segment membership for downstream personalization and A/B testing.

## Files

- `rfm_segmentation.ipynb` — main analysis notebook with data cleaning, RFM scoring, clustering, and visualizations.
- `segments.csv` — per-customer segment assignment (exported from the notebook).
- `segment_summary.csv` — aggregated metrics by segment (size, avg recency, avg monetary, etc.).
- `retention_strategy.md` — written recommendations and suggested experiments for each segment.
- `requirements.txt` — recommended Python packages to reproduce the environment.

## Data

Place any raw data required by the notebook in the same folder or update the notebook paths. The notebook expects a customer transactions dataset; inspect the first cells of `rfm_segmentation.ipynb` to confirm the exact filename and schema.

## Setup (reproduce locally)

1. Create and activate a Python virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Start Jupyter and open the notebook:

```powershell
jupyter lab
```

Then open `rfm_segmentation.ipynb`.

## How to run

- Run the notebook cells sequentially. Sections are organized as: data load → cleaning → RFM feature creation → scoring → clustering/segmentation → export.
- After running, `segments.csv` and `segment_summary.csv` will be overwritten with updated exports.

## Outputs and interpretation

- `segments.csv`: customer-level assignments that can be joined to CRM or used for campaign targeting.
- `segment_summary.csv`: use these metrics to design offers (e.g., winback for high recency + low frequency; VIP perks for high monetary segments).

## Best practices

- Avoid committing `.ipynb_checkpoints/` — you can add it to `.gitignore`.
- Keep `requirements.txt` updated when you add new libraries.
- If sharing results, export key figures and the `segment_summary.csv` rather than the full notebook if privacy is a concern.

## Contribution & Contact

If you want changes or additions (new visualizations, metrics, or a script-based pipeline), open an issue or create a PR. For quick questions, add a comment in the notebook.

---

This README expands the project context and reproduction steps; let me know if you want an extended methods section or a dedicated `scripts/` pipeline for automated exports.
