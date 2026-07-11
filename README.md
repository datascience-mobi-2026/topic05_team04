# topic05_team04

# Abstract
Esophageal carcinoma (ESCA) is a highly aggressive cancer of the esophagus with one of the highest cancer-related mortality rates worldwide. In this project, we aim to investigate the genomic and transcriptomic landscape of ESCA using publicly available data from The Cancer Genome Atlas (TCGA). The cohort comprises 185 patients, including both esophageal squamous cell carcinoma (ESCC) and esophageal adenocarcinoma (EAC), the two major subtypes of the disease. We integrated five layers of molecular data: single nucleotide variations (SNVs), copy number variations (CNVs), somatic copy number alterations (sCNAs), gene expression (RNA-seq) for tumor tissue and 12 healthy samples, as well as clinical metadata. Using biostatistical methods, including PCA and statistical significance testing, our objective was to investigate relevant mutations, distinguish clinical subtypes, uncover genotype-phenotype correlations, identify potential biomarkers, and evaluate the prognostic relevance of certain genomic features.
Some of our analyses included the construction of a custom oncoprint to visualize recurrent SNV and sCNA events, unsupervised clustering and principal component analysis (PCA) of expression data to distinguish molecular subtypes, differential expression analysis between tumor and healthy tissue, genome-wide survival association testing via a custom log-rank test implementation, and multivariate Cox proportional hazards regression for survival prognosis modeling. 
Our analyses confirm the transcriptomic distinctness of ESCC and EAC, identify six genomic regions with significant impact of copy  number status on overall survival, and highlight HPCAL1 as a novel candidate prognostic marker in ESCA — a finding supported by recent  literature in other cancer types. Furthermore, upregulation of checkpoint ligands such as PD-L1 suggests potential responsiveness to  immune checkpoint inhibitor therapy in a subset of patients.
All analyses were performed in R using Bioconductor packages and implementations of standard bioinformatical methods.

# Packages and methods
For our analysis, we tried to use as little packages as possible, and implement most of the functions ourselves. However, for some calibrations and plot visualizations, certain packages were required in addition to Base R:
- Bioconductor
- TCGAbiolinks
- SummarizedExperiment
- maftools
- ggplot2
- ggrepel
- survival
- GSVA
- msigdbr
- corrplot


# How our code is structured
We structured the final code of all our analysis steps into the final document "TCGA-ESCA..." which can be found in our main branch. The code is ordered by projects 1-5 with subsections for each project. There is also the section "0. Data Download" at the beginning of our code, which downloads all the data from the TCGA databank and annotates it in a way so that it can be used in our analysis. If the chunks are run subsequently from top to bottom, the code should work flawlessly. Between each chunk, there are descriptions of the applied methods and relevance of the analysis, as well as some biological interpretation of our findings.
