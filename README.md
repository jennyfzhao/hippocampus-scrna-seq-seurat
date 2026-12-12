# Hippocampus single-cell RNA-seq analysis with Seurat

This repository brings together two stages of a hippocampus single-cell RNA-seq analysis: quality-control threshold evaluation and a broader Seurat workflow examining replicate integration and downstream analysis.

| Stage | Folder | Analysis and saved report |
| --- | --- | --- |
| Quality-control evaluation | [01-quality-control](01-quality-control/) | [R Markdown](01-quality-control/single-cell-lab-qc-thresholds.rmd) · [HTML report](01-quality-control/single-cell-lab-qc-thresholds.html) · [Decision record](01-quality-control/decision_record.md) |
| Single-cell workflow | [02-single-cell-workflow](02-single-cell-workflow/) | [R Markdown](02-single-cell-workflow/analysis.Rmd) · [HTML report](02-single-cell-workflow/analysis.html) |

## Source repositories

These analyses were originally developed for Boston University BF528. Both repositories were copied into separate folders with their Git commit histories preserved:

- [Lab 12: single-cell QC](https://github.com/bu-bioinfo-classrooms/bu-cds-bf528-lab12-single-cell-qc-part1-jennyfzhao)
- [Lab 15: single-cell workflow](https://github.com/bu-bioinfo-classrooms/bu-cds-bf528-lab15-single-cell-workflow-jennyfzhao)

The folders preserve the original analysis files and saved reports. Run each analysis from its own folder and review its input paths and dependencies before rendering. The existing reports can be downloaded and opened in a browser without rerunning the analyses.
