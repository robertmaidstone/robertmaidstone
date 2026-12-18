## Dr Robert Maidstone

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.co.uk/citations?hl=en&user=DZsXj_8AAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-3482-3246)

I'm a health data scientist and medical statistician with over 10 years' experience applying statistical, machine learning and computational methods to large-scale clinical, epidemiological and multi-omics datasets. My background spans epidemiology, computational biology, methodological development and reproducible research. I’m currently applying this expertise to the development of data-driven digital health tools at WombWise.

#### What I do:

- Large-scale epidemiological modelling
- Reproducible pipelines for clinical and 'omics data
- ML + statistical methods for clinical, population health and 'omics datasets
- Circadian biology and shift work research
- Communicating conclusions to policy and clinical audiences

#### Skills I use:
**Languages & Tools:** R (tidyverse, data.table, Bioconductor), Python (pandas, NumPy, scikit-learn, FastAPI), SQL (PostgreSQL), Stan, Git, Quarto

**Methods:** Epidemiology, survival analysis, causal inference, machine learning, Gaussian processes, Bayesian modelling, multi-omics analysis.

**Infrastructure & Platforms:** Docker, AWS (ECS, Fargate, ECR), HPC, UK Biobank, Our Future Health

## Featured Projects

- Synthetic Healthcare Readmission Study (Python, SQL, PostgreSQL)
- Asthma and Shift Working in UK Biobank (R, Epidemiology)
- GP Circadian Omics (R, Stan, Gaussian Processes)

## Projects

Listed below are my publications and projects with associated GitHub repositories, grouped by category. For a full list of my publications please see my [![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.co.uk/citations?hl=en&user=DZsXj_8AAAAJ).

### 'Omic Data Analysis

- **Analysis of the circadian liver transcriptome in WT and GR liver specific KO mice** 
     - [gr-circadian-transcriptome](https://github.com/robertmaidstone/gr-circadian-transcriptome) Contains code for reproducing all figures. Including rhythmicity analysis using compareRhythms, clustering analysis and combining multiple 'omic data sets both novel and from the literature. [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/GR_CircadianLiverTranscriptome)
     - [Paper:](https://www.nature.com/articles/s44323-025-00068-8) *Glucocorticoid-dependence and independence of the circadian liver transcriptome.* Maidstone et al., NPJ Biological Timing and Sleep, 2026.
       
- **Transcriptomic analysis of a chronic inflammatory arthritis mouse model** 
     - [cia-circadian-transcriptome](https://github.com/robertmaidstone/cia-circadian-transcriptome) Contains R code for analysis and plotting of metabolomics, phosphoproteomics and transcriptomics data from the chronic inflammatory mouse model. [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/CIAanalysis_forpaper)
     - [Paper:](https://www.pnas.org/doi/full/10.1073/pnas.2112781119) *Chronic inflammatory arthritis drives systemic changes in circadian energy metabolism.* Downton et al., Immunology and Inflammation, 2022
       
- **Translational Efficiency** We wanted to compare relationships of translational efficiency with 5' UTR length and GC content percentage between control and BUD23 specific siRNA.
     - [bud23-translational-efficiency](https://github.com/robertmaidstone/bud23-translational-efficiency) Contains R functions and pipelines for calculation of translational efficiency from siRNA plots, comparing ratios of heavy and light polysome fractions.  [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/Translational_Efficiency)
     - [Paper:](https://pubmed.ncbi.nlm.nih.gov/31939735/) *Cardiac mitochondrial function depends on BUD23 mediated ribosome programming.* Baxter et al., Elife, 2020

### Clinical Data Analysis

- **Airway Resistance Data** Contains the full analysis pipeline for a respiratory study investigating how airway resistance varies across time, genotype, and allergen exposure. The project focuses on methacholine dose–response curves and the temporal rhythmicity of derived resistance metrics. The data are derived from a mouse model but use clinically relevant respiratory outcome measures.
     - [circadian-airway-resistance](https://github.com/robertmaidstone/circadian-airway-resistance) [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/AirwayResistance)
- **Circadian Breath Volatiles** Harmonic regression on breath volatile compounds to analyse rhythmicity.
     - [chronotherapy-circadian-breathomics](https://github.com/robertmaidstone/chronotherapy-circadian-breathomics) [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/CircadianBreathVolatiles)
     - [Paper:](https://publications.ersnet.org/content/erjor/11/6/00277-2025) *Circadian variability in breath volatiles is affected by the timing of inhaled corticosteroids in asthma.* Wang et al., ERJ Open Research, 2025.
- **GP rhythmicity detection in 'omic data** REPOSITORY PRIVATE AT MOMENT
     - [gp-circadian-omics](https://github.com/robertmaidstone/gp-circadian-omics) [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/GP_periodic_detection) [![Stan](https://img.shields.io/badge/Stan-CC0000?logo=stan&logoColor=white)](https://github.com/robertmaidstone/GP_periodic_detection)

### Epidemiology

- **Female night shift working and asthma in UK Biobank** Cross-sectional study on UK Biobank data investigating the effect of genetic sex on associations between night shift working and asthma. We found that increasing shift work frequency is more strongly related to asthma in females than in males which could have major public health implications.
    - [asthma-shiftwork-ukb-female](https://github.com/robertmaidstone/asthma-shiftwork-ukb-female) Contains code for running analyses presented in paper. Data cleaning and handling of UK Biobank data, fitting logistic regression models, calculating interactions between variables, mediation analysis and plotting of key results. [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/AsthmaInFemaleNightShift)
    - [Paper:](https://publications.ersnet.org/content/erjor/11/6/00137-2025.abstract) *Increased risk of asthma in female night shift workers.* Maidstone et al., ERJ Open Research, 2025. 

- **Our Future Health functions and pipelines** Ongoing research using the Our Future Health resource to conduct both cross-sectional and prospective analyses.
     - [asthma-shiftwork-ofh](https://github.com/robertmaidstone/asthma-shiftwork-ofh) [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/ofh-shiftwork)

- **Asthma and shift working in UK Biobank** Cross-sectional study on UK Biobank data investigating effect of shift working and chronotype on asthma.  
    - [asthma-shiftwork-ukb](https://github.com/robertmaidstone/asthma-shiftwork-ukb) [![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://github.com/robertmaidstone/Asthma_ShiftWork_UKB)
    - [Paper:](https://thorax.bmj.com/content/76/1/53) *Night shift work is associated with an increased risk of asthma.* Maidstone et al., Thorax, 2021.

### Health Data Science & Analytics
- **Synthetic Healthcare Readmission Study** End-to-end healthcare analytics project using SQL, PostgreSQL and Python. Generates synthetic patient and admission data, stores it in a relational healthcare database, and performs reproducible analysis of length of stay, admissions and patient characteristics using SQL, pandas and Jupyter notebooks.
    - [readmission-study](https://github.com/robertmaidstone/readmission-study) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
### Other
- **Personal Website**
  - [website](https://github.com/robertmaidstone/website) website repository containing quarto code to create personal website [![Quarto](https://img.shields.io/badge/Quarto-4A90E2?logo=quarto&logoColor=white)](https://github.com/robertmaidstone/website)
  - [Website](https://personalpages.manchester.ac.uk/staff/robert.maidstone/)
- **University of Manchester UK Biobank Users Group**
  - [uom-ukb-usergroup](https://github.com/robertmaidstone/uom-ukb-usergroup) Contains files relating to the UK Biobank Users Group at the University of Manchester
