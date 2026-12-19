# lab_qc_python_analytics
Pharmaceutical Laboratory QC data validation and analytics project in Python (Pandas, NumPy, Matplotlib) covering OOS detection, GMP calibration audits, and turnaround time analysis.
## Datasets Modeled
* *instruments_df*: Analytical equipment, calibration due dates, and operational status.
* *samples_df*: Incoming pharmaceutical batches, sample types, and priority (URGENT / STANDARD).
* *test_runs_df*: Measured analytical results, regulatory specification limits, and timestamps.
* *validation_logs_df*: QA reviewer sign-offs and compliance statuses.

## Key Analyses
1. *Out-of-Specification (OOS) Detection*: Flags readings outside lower/upper spec limits and calculates deviation magnitude.
2. *GMP Calibration Audit*: Identifies test runs executed on instruments past their calibration due date.
3. *Product QC Pass Rates*: Aggregates batch pass rates by drug product to spotlight quality risks.
4. *Lab Turnaround Time (TAT)*: Measures average, min, and max processing times by priority and sample type.
5. *ALCOA+ Data Integrity Audit*: Left-merges QA logs to catch completed runs missing reviewer sign-off.
6. *Visual Dashboard*: Side-by-side Matplotlib bar charts summarizing product pass rates and priority turnaround times.
