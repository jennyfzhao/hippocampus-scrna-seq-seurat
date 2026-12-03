# Decision record

| Decision | Setting | Source or rationale |
| --- | --- | --- |
| Input data | Two P7 mouse hippocampus Cell Ranger filtered matrices from GEO GSE158450, supplied on the BU SCC | The paper also recovered additional barcodes for replicate 1 with DropletUtils. I used the supplied matrices as my starting point. |
| Published QC | 700–5,000 detected genes and at most 20% mitochondrial UMIs | Joglekar et al. (2021), Methods |
| Lenient QC | Lowered the minimum to 200 genes and held the other limits fixed | Analysis choice to isolate the effect of the minimum gene cutoff |
| Comparison cutoff | Tested 350 genes with the same upper gene and mitochondrial limits | The paper used 350 for a lower-depth prefrontal cortex replicate. Applying it to hippocampus was my comparison choice. |
| Mitochondrial fraction | Calculated the percentage of UMIs assigned to genes beginning with `mt-` | Implementation choice. The pattern matched 13 genes in each replicate. |
| Preprocessing | Merged replicates, log-normalized to 10,000 counts per cell, selected 2,000 variable genes, and scaled without regression or batch integration | Merging and the normalization scale follow the paper. The feature count and scaling without regression are analysis choices. The paper reports regressing total UMIs and mitochondrial percentage. |
| PCA and clustering | Computed 50 PCs for the elbow plot. Used the first 30 for the neighbor graph and Louvain clustering at resolution 0.6. | The 30 PCs, Louvain algorithm, and resolution follow the paper. Computing 50 PCs for the elbow plot was an analysis choice. |
| UMAP and annotation | Used 30 PCs for UMAP, seed 42, and marker expression for tentative broad cell labels | Analysis choices |

[Joglekar et al. (2021)](https://doi.org/10.1038/s41467-020-20343-5)  
[GEO GSE158450](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE158450)