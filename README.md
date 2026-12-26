# PBMC3K-scRNAseq-Scanpy-Analysis
Single cell RNA-seq analysis of human PBMCs using Scanpy, covering QC, clustering, cell type annotation, differential expression, and pathway enrichment

Single-Cell RNA Sequencing Analysis of Human PBMCs Using Scanpy

Project Overview

This project explores single-cell RNA sequencing (scRNA-seq) data from human Peripheral Blood Mononuclear Cells (PBMCs) using Python and Scanpy.

The aim was to perform quality control, identify cell populations, annotate cell types, investigate differentially expressed genes, and explore their associated biological processes and pathways.

Dataset

- Dataset: PBMC3K
- Source: Scanpy built-in dataset
- Original dimensions: 2,700 cells × 32,738 genes

Tools and Technologies

- Python
- Scanpy
- AnnData
- Pandas
- NumPy
- Matplotlib
- GSEApy
- JupyterLab

Analysis Workflow

The analysis followed these major steps:

1. Data acquisition and exploration.
2. Quality control and cell filtering.
3. Normalisation and log transformation.
4. Highly variable gene identification.
5. Data scaling.
6. Principal Component Analysis (PCA).
7. Neighbour graph construction.
8. Uniform Manifold Approximation and Projection (UMAP).
9. Leiden clustering.
10. Cell-type annotation using marker genes.
11. Cell-type validation using marker-gene expression.
12. Differential expression analysis.
13. Gene Ontology (GO) enrichment.
14. KEGG pathway enrichment.
15. Reactome pathway enrichment.
16. Result visualisation and export.

Cell-Type Annotation

Seven cell populations were identified and annotated:

- T cells
- B cells
- NK/cytotoxic cells
- Monocytes
- Dendritic cells
- Platelets
- Proliferating cells

Marker genes were used to support the cell-type annotations.

Differential Expression Analysis

Differential expression analysis was performed to compare T cells against B cells using the Wilcoxon rank-sum test.

Results

- Total significant differentially expressed genes: 415
- Upregulated in T cells: 256
- Downregulated in T cells: 159

Significance was determined using an adjusted p-value threshold of less than 0.05.

Functional Enrichment Analysis

Gene enrichment analysis was performed using GSEApy.

The following analyses were conducted:

- Gene Ontology Biological Process (GO-BP)
- KEGG pathway enrichment
- Reactome pathway enrichment

Key GO Findings

Genes upregulated in T cells showed enrichment in processes including:

- Cytoplasmic translation
- Peptide biosynthetic process
- Positive regulation of T-cell activation
- T-cell activation

Genes relatively more highly expressed in B cells showed enrichment in:

- Immunoglobulin-mediated immune response
- Antigen processing and presentation
- B-cell activation
- B-cell receptor signalling

Output Files

The analysis results were exported into CSV files:

- "Tcell_vs_Bcell_DEGs.csv"
- "GO_upregulated.csv"
- "GO_downregulated.csv"
- "KEGG_upregulated.csv"
- "KEGG_downregulated.csv"
- "Reactome_upregulated.csv"
- "Reactome_downregulated.csv"

The processed AnnData object was saved as:

- "PBMC3K_processed.h5ad"

How to Run the Project

1. Clone this repository.
2. Install the required Python packages.
3. Open the Jupyter notebook.
4. Run the notebook cells in sequence.

Example installation:

pip install scanpy gseapy pandas numpy matplotlib

Conclusion

This project demonstrates the application of single-cell RNA sequencing analysis to identify distinct immune cell populations, investigate differences in gene expression, and explore the biological processes associated with those differences.

It provided practical experience in scRNA-seq data processing, visualisation, clustering, cell-type annotation, differential expression analysis, and functional enrichment.

Author

Abdulgafar Popoola

Biotechnology | Bioinformatics | Computational Biology
