# TCGA-BRCA: Tumor vs Normal Differential Expression Analysis

A beginner-friendly bioinformatics project that identifies genes expressed differently between breast tumor and normal breast tissue using public RNA-seq data from The Cancer Genome Atlas (TCGA-BRCA). It covers the core steps of a standard RNA-seq workflow in R.

## Project overview

**Question:** Which genes are differentially expressed in breast tumor tissue compared with normal tissue, and what biological processes do they point to?

**Data:** TCGA-BRCA, STAR gene counts, from the [GDC Data Portal](https://portal.gdc.cancer.gov/). A random subset of 40 primary tumor and 40 solid tissue normal samples is used to keep the analysis fast on a laptop. The sample size is adjustable in the script.

## Workflow

1. Select a reproducible random subset of samples (`set.seed(123)`)
2. Download count files from the GDC API and build a count matrix
3. Filter low-count genes
4. Differential expression with **DESeq2** (Tumor vs Normal)
5. Visualization: PCA, volcano plot, MA plot, heatmap of the top 50 genes
6. Functional enrichment (GO biological process, KEGG) with **clusterProfiler**
7. Sanity check against known breast cancer genes
8. Bonus analyses:
   - ER-high vs ER-low tumors, using ESR1 expression as a proxy for ER status
   - Kaplan-Meier survival analysis of a selected gene (example: MKI67)

## Repository structure

```
.
├── brca_tumor_vs_normal_analysis.R   # main script (run top to bottom)
├── README.md
├── results/                          # plots and tables (created by the script)
└── manual_gdc/                       # downloaded count files (not tracked)
```

## Requirements

- R >= 4.3 and Bioconductor >= 3.18
- Internet connection (GDC download, KEGG)
- About 1 GB of free disk space for the downloaded files

Install the packages once:

```r
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")
BiocManager::install(c("TCGAbiolinks", "DESeq2", "SummarizedExperiment",
                       "clusterProfiler", "org.Hs.eg.db", "enrichplot"))
install.packages(c("ggplot2", "ggrepel", "dplyr", "pheatmap", "survival"))
```

## How to run

1. Clone the repository and open the project folder in RStudio.
2. Open `brca_tumor_vs_normal_analysis.R`.
3. Run the script section by section (Ctrl/Cmd + Enter), or the whole script with `source("brca_tumor_vs_normal_analysis.R")`.
4. Find all outputs in the `results/` folder.

To change the sample size, edit `N_PER_GROUP` at the top of the script.

## Outputs

| File | Description |
|---|---|
| `01_PCA.png` | PCA of tumor and normal samples |
| `02_volcano.png` | Volcano plot of differential expression |
| `03_MA_plot.png` | MA plot |
| `04_heatmap_top50.png` | Heatmap of the top 50 differentially expressed genes |
| `05_GO_up.png`, `06_GO_down.png` | GO enrichment for up- and down-regulated genes |
| `07_KEGG_up.png` | KEGG pathway enrichment (if significant pathways exist) |
| `08_KM_MKI67.png` | Kaplan-Meier plot for the chosen gene |
| `DE_tumor_vs_normal.csv` | Full differential expression results |
| `DE_ER_low_vs_high.csv` | ER-low vs ER-high tumor comparison |
| `GO_*.csv` | Enriched GO terms |
| `sessionInfo.txt` | R and package versions for reproducibility |

## Results

1. PCA Plot
<img width="1490" height="1016" alt="PCAPlot" src="https://github.com/user-attachments/assets/266d2132-b0e6-4c9f-8941-1b9ffc403f75" />
2. Volcano Plot
<img width="1490" height="1016" alt="Volcanoplot" src="https://github.com/user-attachments/assets/313a8801-1d93-499f-87e2-1d35a0ebca40" />
3. HeatMap
<img width="2400" height="2700" alt="04_heatmap_top50" src="https://github.com/user-attachments/assets/ab47db09-60a6-4529-9956-125c4a1c7c81" />
4. GO Cluster
<img width="1902" height="1376" alt="GO Cluster" src="https://github.com/user-attachments/assets/d4c48928-c975-4fda-acfa-4226cadb7faa" />
5. KEGG Plot
<img width="1902" height="1376" alt="KEGGPlot" src="https://github.com/user-attachments/assets/1e649cae-4a94-4052-8131-62945f453ab1" />


Summary of findings (fill in from your run):

- Number of significantly up-regulated genes: 3681
- Number of significantly down-regulated genes: 3431
- Number of Non-significant genes:  18657
- Top enriched processes:                                  Description Count
GO:0000280                                            nuclear division   114
GO:0007059                                      chromosome segregation   110
GO:1905818                         regulation of chromosome separation    38
GO:0000070                        mitotic sister chromatid segregation    68
GO:0048285                                           organelle fission   118
GO:0000075                             cell cycle checkpoint signaling    64
GO:0098813                              nuclear chromosome segregation    89
GO:0140014                                    mitotic nuclear division    82
GO:0033046         negative regulation of sister chromatid segregation    30
GO:0033048 negative regulation of mitotic sister chromatid segregation    30
               p.adjust
GO:0000280 6.494663e-11
GO:0007059 2.369850e-09
GO:1905818 2.369850e-09
GO:0000070 2.514240e-09
GO:0048285 2.514240e-09
GO:0000075 5.430395e-09
GO:0098813 5.430395e-09
GO:0140014 7.398412e-09
GO:0033046 7.398412e-09
GO:0033048 7.398412e-09
> 
> # Top 10 GO terms for down-regulated genes
                                                                         Description
GO:0001525                                                              angiogenesis
GO:0044057                                              regulation of system process
GO:0008015                                                         blood circulation
GO:0007188 adenylate cyclase-modulating G protein-coupled receptor signaling pathway
GO:0007189 adenylate cyclase-activating G protein-coupled receptor signaling pathway
GO:0010817                                              regulation of hormone levels
GO:0003012                                                     muscle system process
GO:1903522                                           regulation of blood circulation
GO:1901342                                     regulation of vasculature development
GO:0045765                                                regulation of angiogenesis
           Count     p.adjust
GO:0001525   140 9.341056e-22
GO:0044057   145 2.041780e-21
GO:0008015   133 7.826477e-21
GO:0007188    81 1.507858e-15
GO:0007189    59 1.595081e-13
GO:0010817   116 3.249949e-13
GO:0003012   112 4.545455e-12
GO:1903522    74 4.639988e-12
GO:1901342    84 8.741085e-12
GO:0045765    82 1.513359e-11
- Known genes behaved as expected (e.g. MKI67 and TOP2A up in tumor; ADIPOQ and PLIN1 down): Yes
  gene_name log2FoldChange         padj expected observed matches
1     TOP2A       3.922662 3.433923e-40       Up       Up    TRUE
2     MKI67       3.640375 8.887537e-36       Up       Up    TRUE
3     PLIN1      -5.534434 1.685289e-33     Down     Down    TRUE
4    ADIPOQ      -5.309552 6.060846e-24     Down     Down    TRUE

## Methods summary

- **Normalization and testing:** DESeq2 default pipeline (median-of-ratios size factors, negative binomial model, Benjamini-Hochberg FDR).
- **Filtering:** genes with at least 10 counts in at least 10 samples.
- **Significance thresholds:** adjusted p-value < 0.05 and |log2 fold change| > 1.
- **Visualization transform:** variance-stabilizing transformation (`vst`) for PCA and heatmap.
- **Enrichment:** `enrichGO` (biological process, gene symbols) and `enrichKEGG`, with all tested genes as the background universe.

## Limitations

- Only 80 samples are used, so the analysis has limited statistical power.
- Samples are not matched by patient, and no batch or clinical covariates are included in the model.
- ESR1 expression is only a rough proxy for ER status. The ER comparison is an exploratory exercise, and ESR1 appears at the top of that table by construction.
- With about 40 tumors, very few patients have died during follow-up, so the survival analysis is for learning how Kaplan-Meier plots work, not for drawing conclusions.
- TCGA tumors are heterogeneous, so DESeq2 may report a higher fraction of outlier genes than in simpler experiments.

## Possible extensions

- Use all ~1,100 tumors and ~110 normals
- Compare true ER-positive vs ER-negative tumors using clinical data from cBioPortal
- Compare PAM50 subtypes
- Add batch correction or covariates (age, stage)
- Run gene set enrichment analysis (GSEA) with ranked fold changes
- Run a survival analysis on the full cohort with a Cox model

## Troubleshooting

- **`object '%>%' is not exported by 'namespace:rvest'` when loading TCGAbiolinks:** install an older rvest, `remotes::install_version("rvest", "1.0.4", upgrade = "never")`, then restart R.
- **`GDCdownload` fails or files are truncated:** this script downloads files directly with retries. Re-run the download section to fetch any missing files.
- **Plots not showing in RStudio:** open the saved PNGs in `results/`, or set RStudio Settings → General → Graphics → Backend to AGG.
- **`unable to find an inherited method for function 'select'`:** a name clash between dplyr and Bioconductor. The script uses `dplyr::select` to avoid it.

## Data and acknowledgments

- Data: [TCGA-BRCA](https://portal.gdc.cancer.gov/projects/TCGA-BRCA) via the NCI Genomic Data Commons. TCGA data are publicly available. Please follow the GDC data use policies.
- Tools: DESeq2, clusterProfiler, TCGAbiolinks, survival, ggplot2, pheatmap.

## License

Add a license of your choice (for example MIT) for the code in this repository.
