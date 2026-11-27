# Bulk RNA-seq analysis of TCGA breast cancer

Analysis of TCGA breast-cancer RNA-seq data in R, comparing ER-positive and ER-negative
tumours.

| Folder | Analysis | Main packages |
|---|---|---|
| `DEA/` | Differential expression analysis (ER status), volcano plot and heatmap | DESeq2, pheatmap, ggplot2 |
| `Pathway/` | Gene set enrichment on MSigDB Hallmark gene sets (`h.all.v2023.2`) | fgsea, clusterProfiler |
| `UMAP/` | UMAP of log expression to show sample structure | umap, ggplot2 |

Each folder has the R script, an R Markdown version and the knitted PDF with results.

## Data

TCGA BRCA mRNA expression (RSEM) and clinical data, downloaded from cBioPortal. The data
are not included; set the file paths at the top of each script to your local copy.
