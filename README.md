# Data Analysis - Molecular Biotechnology, Heidelberg University 2026
## Group 5.4 - Analyzing Somatic Mutations in TCGA-ESCA

### Abstract
Esophageal carcinoma (ESCA) is a highly aggressive cancer of the esophagus with one of the highest cancer-related mortality rates worldwide. In this project, we aim to investigate the genomic and transcriptomic landscape of ESCA using publicly available data from The Cancer Genome Atlas (TCGA). The cohort comprises 185 patients, including both esophageal squamous cell carcinoma (ESCC) and esophageal adenocarcinoma (EAC), the two major subtypes of the disease. We integrated five layers of molecular data: single nucleotide variations (SNVs), copy number variations (CNVs), somatic copy number alterations (sCNAs), gene expression (RNA-seq) for tumor tissue and 12 healthy samples, as well as clinical metadata. Using biostatistical methods, including PCA and statistical significance testing, our objective was to investigate relevant mutations, distinguish clinical subtypes, uncover genotype-phenotype correlations, identify potential biomarkers, and evaluate the prognostic relevance of certain genomic features. Analyses were performed in R using Bioconductor packages alongside self-designed implementations of certain functions.

### Project Overview And Structure
To ensure a structured approach to our project, we divided the intended analyses in five subprojects, some of which are interdependent or influence one another.
Over the course of our project, we first focused on examining the provided datasets independently of one another before attempting to identify biologically relevant connections by integrating multiple datasets:
- Subproject 1: SNV Oncoprint
- Subproject 2: Integrated SNV + sCNA Oncoprint and CNV Analysis
- Subproject 3: Healthy vs. Tumor Samples
- Subproject 4: Subtypes
- Subproject 5: Survival Analysis

Over the course of our project, we used several branches to avoid conflicts during code editing, however all of our final code can be found in the main branch while the other branches can be disregarded. We structured the final code of all our analysis steps into the document "5.4Code.Rmd" which can be found in our main branch alongside the same document as a pdf version called "5.4Code.pdf". The code is ordered by projects 1-5 with subsections for each project (have a look at outline). There is also the section "0: Data Download" at the beginning of our code, which downloads all the data from the TCGA databank and annotates it in a way so that it can be used in our analysis. 
If the chunks are run subsequently from top to bottom, the code should work flawlessly. Between each chunk, there are descriptions of the applied methods and relevance of the analysis, as well as some biological interpretation of our findings.
Over the course of our project, we used several branches to avoid conflicts during code editing, however all of our final code can be found in the main branch while the other branches can be disregarded.

### Data
All data was obtained from TCGA-ESCA via the GDC portal with TCGAbiolinks using the instructions from GitHub.

### Dependencies and packages
R version 4.1.0 or higher required.

For our analysis, we tried to use as little packages as possible, and implement most of the functions ourselves. However, for some calibrations and plot visualizations, certain packages were required in addition to Base R:
- Bioconductor
- TCGAbiolinks
- SummarizedExperiment
- maftools
- ggplot2
- patchwork
- pheatmap
- ggrepel
- survival
- GSVA
- msigdbr
- corrplot

### How to Run
1. Open the final Rmd "TCGA-ESCA_Subgroup_4.Rmd" in RStudio
2. Run all chunks from top to bottom

Important: Dont forget to run the section 0. which ensures that the data is loaded via the setup chunk.
Although we worked on the five subprojects independently, we ensured that in the final Rmd the chunks must be run in order.
Some later chunks depend on variables created in earlier ones. Do not run chunks out of sequence (in your first run).

### Results Overview
Our results show TP53 as the predominant driver of ESCA, with chromatin remodeling genes (KMT2D, KMT2C, ARID1A, SMARCA4 and ASXL3) among the most recurrently mutated. A Fisher's Exact Test suggests mutual exclusivity between TP53 and SMARCA4/KMT2D, and co-occurrence of ERBB2 and ERBB4. On a broader genomic level, ESCA shows several recurrent amplifications and deletions, which points to non-random genomic instability. These copy number variations (CNVs) are not random at the single-gene level, but rather come in genomic clusters. The two subtypes are transcriptomically highly distinct, with the top 50 differentially expressed genes separating both subtypes. Tumor and healthy samples also show distinct expression profiles, with CXCL1, MMP3, and several known oncogenes strongly upregulated in tumor tissue. Many of these relevant driver genes show a clear correlation with genomic amplification. However, we also noticed that some overexpressed genes were not significantly associated with amplification, showing that expression can also result from mechanisms other than gene amplification. In addition, clinically relevant checkpoint ligands such as CD86 are also significantly upregulated in tumor samples compared to matched healthy tissue, suggesting potential responsiveness to immune checkpoint inhibitor therapy for certain patients of the disease. Genome-wide Logrank-Tests identified six genomic regions in which copy number status significantly impacts overall survival. A Cox regression model built from the copy number status of top significant genes achieved a concordance index of 0.63, enabling stratification of patients into distinct survival risk groups. Finally, HPCAL1 was highlighted as a potential prognostic biomarker, since both its amplification and elevated expression levels show negative impact on survival, a finding supported by recent literature.

