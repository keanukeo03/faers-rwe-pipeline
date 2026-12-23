## Data Source
This project uses post-market adverse event reports from the U.S. Food and Drug Administration's **FDA Adverse Event Reporting System (FAERS)** (FDA notes has transitioned to the **FDA Adverse Event Monitoring System (AEMS)**) covering submissions from manufacturers, healthcare professionals, and consumers.

- Official database overview: [FDA FAERS Database](https://www.fda.gov/drugs/drug-approvals-and-databases/fda-adverse-event-reporting-system-faers-database)
- Quarterly extract downloads: [FDA Quarterly Data Extract Files](https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html)
- Interactive browser view: [FDA Public Dashboard](https://www.fda.gov/drugs/fda-adverse-event-monitoring-system-aems/fda-adverse-event-monitoring-system-aems-public-dashboard)

Reports are spontaneous and unverified, may contain duplicates or missing fields, and cannot establish incidence rates or prove causality.

## Overview
This repository organizes an end-to-end real-world evidence workflow that ingests raw quarterly FAERS extracts, standardizes them into layered analytical tables, trains baseline outcome-modeling pipelines tracked in MLflow, and runs sensitivity checks to test how outcome-reporting completeness affects model discrimination and calibration.

See `figures/` for the MLflow run comparison and calibration outputs, and `notebooks/03_ml_model_flow.ipynb` for the modeling code.