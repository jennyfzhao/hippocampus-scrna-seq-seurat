# Single-cell RNA-seq analysis of the mouse hippocampus

This project evaluates whether quality control and replicate integration preserve biologically meaningful cell populations in two postnatal day 7 mouse hippocampus samples. The workflow tests three decisions: where to set the QC cutoff, whether to retain a flagged cluster, and whether better replicate mixing justifies changes in cluster structure.

## Workflow specifications

| Stage | Tools and settings | Decision criteria |
| --- | --- | --- |
| QC sensitivity | **Seurat**. Compare minimums of 200, 350, and 700 detected genes with a fixed maximum of 5,000 genes and 20% mitochondrial UMIs. Cluster the 200-gene baseline with 30 PCs at resolution 0.6. | Measure how many cells each cutoff excludes overall and within marker-supported clusters. |
| Clustering and annotation | **Seurat**, **SingleR**, and **celldex**. The downstream workflow uses 500–6,000 detected genes, 1,000–30,000 UMIs, and at most 10% mitochondrial UMIs. It uses 20 PCs and resolution 0.4, then compares reference-based labels with marker expression. | Check whether flagged clusters still have evidence of a coherent cell identity. |
| Replicate integration | **Harmony** corrects the 20 selected Seurat PCs by replicate. Compare unintegrated PCA with the Harmony embedding using UMAP, iLISI, normalized cLISI, cell-type silhouette width, adjusted Rand index, and cluster overlap. | Balance replicate mixing against preservation of broad cell types and smaller clusters. |

## Results

- **QC thresholds affected cell populations unevenly.** Raising the minimum from 200 to 700 detected genes excluded 2,346 of 17,216 cells (13.6%) that passed the lenient filter. It excluded 492 of 676 cells (72.8%) from one astrocyte-like cluster supported by *Aldoc* and *Slc1a3* expression.
- **Annotation informed the QC decision.** In the downstream workflow, cluster 15 had fewer detected genes and a higher mitochondrial fraction. All 204 cells received a neuronal SingleR label and the cluster expressed *Snap25*, supporting its retention for downstream analysis.
- **Harmony improved replicate mixing.** iLISI increased from 1.594 to 1.734 and normalized cLISI remained 0.968. Some neuronal clusters merged, so the unintegrated clusters and marker profiles remain useful for investigating small populations.

| Analysis | Methods | Files |
| --- | --- | --- |
| Quality control | Compare 200, 350, and 700 minimum detected genes while holding the upper gene and mitochondrial limits fixed | [R Markdown](01-quality-control/single-cell-lab-qc-thresholds.rmd) · [HTML report](01-quality-control/single-cell-lab-qc-thresholds.html) · [Decision record](01-quality-control/decision_record.md) |
| Clustering and integration | Evaluate clustering resolutions, annotate with SingleR and marker genes, and compare unintegrated PCA with Harmony | [R Markdown](02-single-cell-workflow/analysis.Rmd) · [HTML report](02-single-cell-workflow/analysis.html) |

Download the HTML reports and open them in a browser to view the saved figures. Both analyses start from the same count matrices and use their own QC settings.

## Reproduce the analysis

### Data

Use the Cell Ranger feature-barcode matrices from [GSE158450](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE158450). For each sample, download the three supplementary files and remove the accession and sample-name prefix so Seurat can find `barcodes.tsv.gz`, `features.tsv.gz`, and `matrix.mtx.gz`.

| Sample | GEO record | Local directory |
| --- | --- | --- |
| Hippocampus replicate 1 | [GSM4800800](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM4800800) | `data/hipp_rep1/` |
| Hippocampus replicate 2 | [GSM4800801](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM4800801) | `data/hipp_rep2/` |

The saved reports were generated from BU's copies of the filtered matrices. The public GEO files are the matching sample accessions. Exact file equivalence has not been verified.

### Environment and rendering

Use R and Pandoc. The saved workflow report records R 4.4.3, Seurat 6.0.0, Harmony 1.2.3, and scIntegrationMetrics 1.2.0. Its session information lists additional package versions. In R, install the dependencies:

```r
install.packages(c("rmarkdown", "Seurat", "dplyr", "ggplot2", "patchwork",
                   "harmony", "mclust", "scales", "BiocManager", "remotes"))
BiocManager::install(c("SingleR", "celldex"))
remotes::install_github("carmonalab/scIntegrationMetrics")
```

Run these commands in R from the repository root. The first call to the SingleR reference may need internet access.

```r
inputs <- list(
  rep1_dir = normalizePath("data/hipp_rep1", mustWork = TRUE),
  rep2_dir = normalizePath("data/hipp_rep2", mustWork = TRUE)
)
rmarkdown::render("01-quality-control/single-cell-lab-qc-thresholds.rmd", params = inputs)
rmarkdown::render("02-single-cell-workflow/analysis.Rmd", params = inputs)
```

## Data citation

Joglekar et al. (2021). *A spatially resolved brain region- and cell type-specific isoform atlas of the postnatal mouse brain*. Nature Communications, 12, 463. [Paper](https://doi.org/10.1038/s41467-020-20343-5)

This project was developed as part of Boston University BF528.
