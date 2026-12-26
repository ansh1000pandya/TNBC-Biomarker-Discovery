2\. Materials and Methods

&#x20;2.1 Data Sources

&#x20; Gene expression and clinical data for the discovery cohort were obtained from The Cancer Genome Atlas Breast Invasive Carcinoma (TCGA-BRCA) project via the UCSC Xena Browser. RNA-seq  expression data (IlluminaHiSeq, log2(x+1) transformed RSEM normalized counts), clinical phenotypes, and curated survival endpoints were downloaded. Triple-negative breast cancer (TNBC) samples were identified using immunohistochemical status of estrogen receptor (ER), progesterone receptor (PR), and HER2 (ER-negative, PR-negative, and HER2-negative). Only primary tumor samples were retained. After filtering, a discovery cohort of 116 TNBC patients with complete overall survival (OS) information was obtained.

For external validation, the Gene Expression Omnibus (GEO) dataset GSE58812 was used. This cohort consists of 107 pure TNBC samples profiled on the Affymetrix Human Genome U133 Plus 2.0 platform. Clinical annotations, including overall survival time, survival event status, metastasis-free survival, age at diagnosis, and receptor status, were extracted from the original SOFT family file. All samples were confirmed as triple-negative (ER-IHC = 0, PR-IHC = 0, HER2-IHC = 0).



2.2 Data Preprocessing and Quality Control

For the TCGA discovery cohort, genes with low expression (expression value ≤ 1 in more than 80% of samples) were filtered out, resulting in 17,815 genes retained for downstream analysis. The expression matrix was used in its original log2(x+1) transformed form. Clinical variables were cleaned and standardized. Pathologic stage was simplified into Stage I, II, III, and IV categories.

For GSE58812, the Series Matrix expression data were processed and matched with the cleaned clinical/survival table extracted from the SOFT file. Survival times were converted from days to years for consistency with the discovery cohort.

All data processing steps were performed in Python (version 3.10) using the pandas, numpy, and related scientific libraries. The complete analysis pipeline is documented in Jupyter notebooks to ensure full reproducibility.

