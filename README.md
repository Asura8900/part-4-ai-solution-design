# Part 4: AI Solution Design

## Overview

This repository contains an AI solution design for the **Healthcare** domain, addressing the problem of **Medical Image Triage** using deep learning.

## Selected Domain
**Healthcare** — Medical Image Triage System

## AI Task Type
**Image Classification** — Classifying incoming X-ray and scan images into 4 urgency tiers to prioritise radiologist review queues.

## Repository Structure

```
part-4-ai-solution-design/
│
├── README.md                          ← This file
├── solution_report.md                 ← Full 8-task solution report
└── diagrams/
    └── solution_architecture.png      ← System architecture diagram
```

## Summary

| Component | Detail |
|---|---|
| **Domain** | Healthcare |
| **Problem** | Manual scan triage causes delayed diagnosis of critical cases |
| **AI Task** | Image Classification |
| **Model** | EfficientNet-B3 with Transfer Learning |
| **Key Metric** | Recall ≥ 95% on Critical class; Resolution time ≤ 15 hours |
| **Primary Risk** | Missed critical diagnoses; mitigated by mandatory human review |

## Files Used
- `ai_usecase_reference_catalog.csv` — Domain and model selection reference
- `business_kpi_sample.csv` — Baseline KPI data for business impact analysis
- `data_dictionary.md` — Dataset descriptions and task guidance

## How to Read This Report

Start with `solution_report.md` which walks through all 8 tasks:
1. Business Domain selection
2. Business Problem definition
3. AI Task Type classification
4. Data Requirement Plan
5. Model Recommendation
6. Evaluation Plan
7. Responsible AI Considerations
8. Final Solution Summary

The `diagrams/solution_architecture.png` illustrates the end-to-end system flow from scan ingestion to radiologist queue management.
