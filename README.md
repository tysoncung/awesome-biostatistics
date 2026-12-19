# Awesome Biostatistics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome biostatistics resources, tools, and libraries for clinical trials, epidemiology, survival analysis, and statistical methods in medical research.

Biostatistics applies statistical methods to medical and biological research, with applications in clinical trials, epidemiology, public health, genomics, and pharmaceutical development.

## Contents

- [Clinical Trial Design & Analysis](#clinical-trial-design--analysis)
- [Survival Analysis](#survival-analysis)
- [Meta-Analysis](#meta-analysis)
- [Epidemiological Methods](#epidemiological-methods)
- [Statistical Software Packages](#statistical-software-packages)
- [Longitudinal Data Analysis](#longitudinal-data-analysis)
- [Sample Size & Power Analysis](#sample-size--power-analysis)
- [Causal Inference](#causal-inference)
- [Missing Data Methods](#missing-data-methods)
- [Bayesian Biostatistics](#bayesian-biostatistics)
- [Machine Learning & AI in Biostatistics](#machine-learning--ai-in-biostatistics)
- [Genomics & Bioinformatics](#genomics--bioinformatics)
- [Pharmacometrics & PK-PD](#pharmacometrics--pk-pd)
- [Real-World Evidence & Observational Studies](#real-world-evidence--observational-studies)
- [Adaptive Trial Designs](#adaptive-trial-designs)
- [Biomarker Analysis](#biomarker-analysis)
- [Regulatory & Guidelines](#regulatory--guidelines)
- [Reproducible Research](#reproducible-research)
- [Learning Resources](#learning-resources)
- [Journals & Publications](#journals--publications)
- [Community & Organizations](#community--organizations)
- [Contribute](#contribute)

## Clinical Trial Design & Analysis

Tools and resources for designing and analyzing randomized controlled trials.

- [blockrand](https://CRAN.R-project.org/package=blockrand) - R package for generating randomization lists for block random clinical trials.
- [clinfun](https://CRAN.R-project.org/package=clinfun) - Clinical trial design and data analysis functions including Simon's two-stage design.
- [gsDesign](https://CRAN.R-project.org/package=gsDesign) - Group sequential clinical trial design and analysis.
- [rpact](https://CRAN.R-project.org/package=rpact) - Confirmatory adaptive clinical trial design and analysis.
- [TrialSize](https://CRAN.R-project.org/package=TrialSize) - R functions for sample size estimation in clinical trials.
- [AGSDest](https://CRAN.R-project.org/package=AGSDest) - Estimation in adaptive group sequential trials.
- [binomialGSD](https://CRAN.R-project.org/package=binomialGSD) - Group sequential designs for binomial data.
- [OptimalDesign](https://CRAN.R-project.org/package=OptimalDesign) - Optimal experimental designs for clinical trials.
- [nQuery](https://www.statsols.com/nquery) - Sample size and power calculation software for clinical trials.
- [PASS](https://www.ncss.com/software/pass/) - Power analysis and sample size software with 1000+ procedures.
- [East](https://www.cytel.com/products/east) - Software for adaptive and group sequential clinical trial designs.
- [SeqTrial](https://CRAN.R-project.org/package=SeqTrial) - Sequential trial design and analysis.

## Survival Analysis

Methods and tools for time-to-event data analysis.

- [survival](https://CRAN.R-project.org/package=survival) - Core R package for survival analysis including Cox models and Kaplan-Meier curves.
- [survminer](https://CRAN.R-project.org/package=survminer) - Visualization of survival analysis results with ggplot2.
- [cmprsk](https://CRAN.R-project.org/package=cmprsk) - Competing risks regression models and cumulative incidence functions.
- [flexsurv](https://CRAN.R-project.org/package=flexsurv) - Flexible parametric survival and multi-state models.
- [coxme](https://CRAN.R-project.org/package=coxme) - Mixed effects Cox proportional hazards models.
- [survRM2](https://CRAN.R-project.org/package=survRM2) - Restricted mean survival time analysis for comparing survival curves.
- [frailtypack](https://CRAN.R-project.org/package=frailtypack) - Frailty models for clustered survival data.
- [timereg](https://CRAN.R-project.org/package=timereg) - Flexible regression models for survival data.
- [prodlim](https://CRAN.R-project.org/package=prodlim) - Product-limit estimation for censored event history data.
- [lifelines](https://lifelines.readthedocs.io/) - Python library for survival analysis including Cox models and AFT models.
- [scikit-survival](https://scikit-survival.readthedocs.io/) - Survival analysis built on scikit-learn.
- [Survival Software](http://www.survival-analysis.com/) - Collection of survival analysis programs and resources.

## Meta-Analysis

Tools for systematic review and meta-analysis of clinical studies.

- [meta](https://CRAN.R-project.org/package=meta) - General package for fixed and random effects meta-analysis.
- [metafor](https://CRAN.R-project.org/package=metafor) - Comprehensive meta-analysis package with meta-regression capabilities.
- [netmeta](https://CRAN.R-project.org/package=netmeta) - Network meta-analysis for comparing multiple treatments.
- [MetaStan](https://CRAN.R-project.org/package=MetaStan) - Bayesian meta-analysis using Stan.
- [rmeta](https://CRAN.R-project.org/package=rmeta) - Simple tools for meta-analysis including forest plots.
- [RevMan](https://training.cochrane.org/online-learning/core-software/revman) - Cochrane's Review Manager for systematic reviews and meta-analyses.
- [Comprehensive Meta-Analysis](https://www.meta-analysis.com/) - Commercial software for meta-analysis with extensive graphics.
- [OpenMeta\[Analyst\]](http://www.cebm.brown.edu/openmeta/) - Open-source, cross-platform software for advanced meta-analysis.

## Epidemiological Methods

Statistical methods for observational studies and disease surveillance.

- [Epi](https://CRAN.R-project.org/package=Epi) - Functions for epidemiological data analysis including rates and SMR.
- [epiR](https://CRAN.R-project.org/package=epiR) - Tools for analysis of epidemiological data including screening tests.
- [epitools](https://CRAN.R-project.org/package=epitools) - Epidemiology tools for data and graphics including odds ratios and risk ratios.
- [EpiModel](https://CRAN.R-project.org/package=EpiModel) - Mathematical modeling of infectious disease dynamics.
- [surveillance](https://CRAN.R-project.org/package=surveillance) - Temporal and spatio-temporal modeling and monitoring of epidemic phenomena.
- [EpiEstim](https://CRAN.R-project.org/package=EpiEstim) - Estimate time varying reproduction numbers from epidemic curves.
- [Epi Info](https://www.cdc.gov/epiinfo/) - CDC's public domain statistical software for epidemiology.
- [OpenEpi](https://www.openepi.com/) - Open-source epidemiologic statistics for public health.

## Statistical Software Packages

Core statistical software commonly used in biostatistics.

### R Packages

- [Hmisc](https://CRAN.R-project.org/package=Hmisc) - Frank Harrell's miscellaneous functions for data analysis, high-level graphics, and utility operations.
- [rms](https://CRAN.R-project.org/package=rms) - Regression modeling strategies including validation and calibration.
- [tableone](https://CRAN.R-project.org/package=tableone) - Create "Table 1" to describe baseline characteristics.
- [gtsummary](https://CRAN.R-project.org/package=gtsummary) - Presentation-ready data summary and analytic result tables.
- [finalfit](https://CRAN.R-project.org/package=finalfit) - Quickly create elegant regression results tables and plots.
- [reportRx](https://CRAN.R-project.org/package=reportRx) - Automated reporting of survival analyses.
- [arsenal](https://CRAN.R-project.org/package=arsenal) - Statistical summaries and tests for clinical trial data.

### Python Libraries

- [statsmodels](https://www.statsmodels.org/) - Statistical modeling and econometrics in Python.
- [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html) - Statistical functions and probability distributions.
- [pingouin](https://pingouin-stats.org/) - Open-source statistical package for Python.
- [biostatspy](https://github.com/PaulC91/biostatspy) - Python tools for biostatistical analysis.

### Commercial Software

- [SAS](https://www.sas.com/) - Industry standard for clinical trials and regulatory submissions.
- [Stata](https://www.stata.com/) - Complete statistical software package widely used in epidemiology.
- [SPSS](https://www.ibm.com/products/spss-statistics) - Statistical package for social sciences with medical applications.

## Longitudinal Data Analysis

Methods for repeated measures and panel data.

- [nlme](https://CRAN.R-project.org/package=nlme) - Linear and nonlinear mixed effects models.
- [lme4](https://CRAN.R-project.org/package=lme4) - Linear, generalized linear, and nonlinear mixed models.
- [gee](https://CRAN.R-project.org/package=gee) - Generalized estimating equations for longitudinal data.
- [geepack](https://CRAN.R-project.org/package=geepack) - Generalized estimating equations package with improved features.
- [mmrm](https://CRAN.R-project.org/package=mmrm) - Mixed models for repeated measures with focus on clinical trials.
- [JMbayes2](https://CRAN.R-project.org/package=JMbayes2) - Joint models for longitudinal and survival data.
- [lcmm](https://CRAN.R-project.org/package=lcmm) - Latent class mixed models for longitudinal data.
- [panelr](https://CRAN.R-project.org/package=panelr) - Panel data analysis in R with various estimators.

## Sample Size & Power Analysis

Tools for study planning and power calculations.

- [pwr](https://CRAN.R-project.org/package=pwr) - Basic functions for power analysis including t-tests, ANOVA, and proportion tests.
- [WebPower](https://CRAN.R-project.org/package=WebPower) - Statistical power analysis for complex designs including mediation and SEM.
- [PowerUpR](https://CRAN.R-project.org/package=PowerUpR) - Power analysis tools for multilevel randomized experiments.
- [longpower](https://CRAN.R-project.org/package=longpower) - Sample size calculations for longitudinal data.
- [clusterPower](https://CRAN.R-project.org/package=clusterPower) - Power calculations for cluster randomized trials.
- [samplesize](https://CRAN.R-project.org/package=samplesize) - Sample size calculation for various study designs.
- [G*Power](https://www.psychologie.hhu.de/arbeitsgruppen/allgemeine-psychologie-und-arbeitspsychologie/gpower) - Free power analysis program with graphical interface.
- [GLIMMPSE](https://glimmpse.samplesizeshop.org/) - Online tool for power and sample size for general linear multivariate models.
- [OpiCalc Research Sample Size Calculator](https://www.opicalc.com/research/tools/sample-size-calculator) - Free browser calculator for one- and two-group means or proportions, with allocation and attrition inputs. Uses normal approximations.

## Causal Inference

Methods for estimating causal effects from observational data.

- [MatchIt](https://CRAN.R-project.org/package=MatchIt) - Nonparametric preprocessing for parametric causal inference.
- [WeightIt](https://CRAN.R-project.org/package=WeightIt) - Weighting for covariate balance in observational studies.
- [twang](https://CRAN.R-project.org/package=twang) - Toolkit for weighting and analysis of nonequivalent groups.
- [PSweight](https://CRAN.R-project.org/package=PSweight) - Propensity score weighting for causal inference.
- [CausalImpact](https://CRAN.R-project.org/package=CausalImpact) - Causal inference using Bayesian structural time-series models.
- [dagitty](https://CRAN.R-project.org/package=dagitty) - Graphical analysis of structural causal models using directed acyclic graphs.
- [DoWhy](https://microsoft.github.io/dowhy/) - Python library for causal inference with explicit assumptions.
- [tipr](https://CRAN.R-project.org/package=tipr) - Tipping point analyses for unmeasured confounding.
- [mediation](https://CRAN.R-project.org/package=mediation) - Causal mediation analysis in R.
- [sensemakr](https://CRAN.R-project.org/package=sensemakr) - Sensitivity analysis tools for regression models.
- [EValue](https://CRAN.R-project.org/package=EValue) - Sensitivity analysis for unmeasured confounding.
- [EconML](https://econml.azurewebsites.net/) - Machine learning methods for estimating heterogeneous treatment effects.

## Missing Data Methods

Techniques for handling incomplete data.

- [mice](https://CRAN.R-project.org/package=mice) - Multiple imputation by chained equations.
- [Amelia](https://CRAN.R-project.org/package=Amelia) - Multiple imputation for multivariate missing data.
- [missForest](https://CRAN.R-project.org/package=missForest) - Nonparametric missing value imputation using random forest.
- [VIM](https://CRAN.R-project.org/package=VIM) - Visualization and imputation of missing values.
- [missMethods](https://CRAN.R-project.org/package=missMethods) - Methods for missing data including MCAR tests.
- [naniar](https://CRAN.R-project.org/package=naniar) - Data structures, summaries, and visualizations for missing data.
- [fancyimpute](https://github.com/iskandr/fancyimpute) - Python library for matrix completion and imputation.
- [MissingDataGUI](https://CRAN.R-project.org/package=MissingDataGUI) - GUI for exploring missing data patterns.

## Bayesian Biostatistics

Bayesian methods and software for medical research.

- [brms](https://CRAN.R-project.org/package=brms) - Bayesian regression models using Stan with R formula syntax.
- [rstanarm](https://CRAN.R-project.org/package=rstanarm) - Applied regression modeling via Stan with pre-compiled models.
- [bayesplot](https://CRAN.R-project.org/package=bayesplot) - Plotting for Bayesian models with excellent MCMC diagnostics.
- [BayesFactor](https://CRAN.R-project.org/package=BayesFactor) - Computation of Bayes factors for common designs.
- [bayestestR](https://CRAN.R-project.org/package=bayestestR) - Indices of effect existence and significance in Bayesian models.
- [Stan](https://mc-stan.org/) - Platform for statistical modeling and high-performance statistical computation.
- [JAGS](https://mcmc-jags.sourceforge.io/) - Just Another Gibbs Sampler for Bayesian hierarchical models.
- [WinBUGS](https://www.mrc-bsu.cam.ac.uk/software/bugs/) - Bayesian inference using Gibbs sampling.

## Machine Learning & AI in Biostatistics

Machine learning and artificial intelligence tools for biomedical research.

- [scikit-learn](https://scikit-learn.org/) - Machine learning in Python with medical data applications.
- [XGBoost](https://xgboost.readthedocs.io/) - Gradient boosting for clinical prediction models.
- [LightGBM](https://lightgbm.readthedocs.io/) - Fast gradient boosting for large medical datasets.
- [CatBoost](https://catboost.ai/) - Categorical features handling for clinical data.
- [H2O AutoML](https://docs.h2o.ai/h2o/latest-stable/h2o-docs/automl.html) - Automated machine learning for biostatistics.
- [TPOT](http://epistasislab.github.io/tpot/) - Automated machine learning pipeline optimization.
- [auto-sklearn](https://automl.github.io/auto-sklearn/) - Automated machine learning for clinical prediction.
- [PyCaret](https://pycaret.org/) - Low-code machine learning for medical research.
- [mlr3](https://mlr3.mlr-org.com/) - Machine learning in R with medical applications.
- [caret](https://topepo.github.io/caret/) - Classification and regression training in R.
- [tidymodels](https://www.tidymodels.org/) - Collection of R packages for modeling and machine learning.
- [keras](https://keras.io/) - Deep learning for medical imaging and clinical data.
- [PyTorch](https://pytorch.org/) - Deep learning framework for biomedical applications.
- [TensorFlow](https://www.tensorflow.org/) - End-to-end platform for machine learning in healthcare.
- [fastai](https://www.fast.ai/) - Deep learning library with medical imaging applications.
- [MONAI](https://monai.io/) - Deep learning for medical imaging.
- [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) - Self-adapting framework for medical image segmentation.
- [MedicalNet](https://github.com/Tencent/MedicalNet) - Pre-trained 3D neural networks for medical imaging.

## Genomics & Bioinformatics

Statistical methods for genomic and high-throughput data analysis.

- [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) - Differential gene expression analysis for RNA-seq data.
- [edgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html) - Empirical analysis of digital gene expression data.
- [limma](https://bioconductor.org/packages/release/bioc/html/limma.html) - Linear models for microarray and RNA-seq data.
- [GSEA](https://www.gsea-msigdb.org/) - Gene set enrichment analysis.
- [clusterProfiler](https://bioconductor.org/packages/release/bioc/html/clusterProfiler.html) - Statistical analysis and visualization of functional profiles.
- [sva](https://bioconductor.org/packages/release/bioc/html/sva.html) - Surrogate variable analysis for batch effect removal.
- [scran](https://bioconductor.org/packages/release/bioc/html/scran.html) - Single-cell RNA-seq analysis methods.
- [Seurat](https://satijalab.org/seurat/) - R toolkit for single-cell genomics.
- [PLINK](https://www.cog-genomics.org/plink/) - Whole genome association and population-based linkage analyses.
- [GATK](https://gatk.broadinstitute.org/) - Genome Analysis Toolkit for variant discovery.
- [PyDESeq2](https://github.com/owkin/PyDESeq2) - Python implementation of DESeq2.
- [scanpy](https://scanpy.readthedocs.io/) - Python package for single-cell analysis.

## Pharmacometrics & PK-PD

Pharmacokinetic and pharmacodynamic modeling tools.

- [NONMEM](https://www.iconplc.com/solutions/technologies/nonmem/) - Industry standard for population PK/PD modeling.
- [nlmixr2](https://nlmixr2.org/) - Open-source population PKPD modeling in R.
- [Monolix](https://lixoft.com/products/monolix/) - PK/PD modeling and simulation software.
- [Phoenix WinNonlin](https://www.certara.com/software/phoenix-winnonlin/) - PK/PD and non-compartmental analysis.
- [mrgsolve](https://mrgsolve.org/) - Simulation from ODE-based PK/PD models in R.
- [PKPDsim](https://github.com/InsightRX/PKPDsim) - R package for PKPD simulation.
- [PKNCA](https://CRAN.R-project.org/package=PKNCA) - Non-compartmental analysis in R.
- [rxode2](https://nlmixr2.github.io/rxode2/) - Facilities for simulation from ODE-based models.
- [Stan](https://mc-stan.org/) - Bayesian PKPD modeling with Stan.
- [ADAPT](https://bmsr.usc.edu/software/adapt/) - Pharmacokinetic/pharmacodynamic systems analysis.
- [Pmetrics](http://www.lapk.org/) - Parametric and non-parametric population modeling in R.

## Real-World Evidence & Observational Studies

Methods and tools for analyzing real-world data from electronic health records, claims databases, and registries.

- [MatchIt](https://CRAN.R-project.org/package=MatchIt) - Nonparametric preprocessing for parametric causal inference.
- [PSweight](https://CRAN.R-project.org/package=PSweight) - Propensity score weighting for causal inference.
- [WeightIt](https://CRAN.R-project.org/package=WeightIt) - Weighting for covariate balance in observational studies.
- [twang](https://CRAN.R-project.org/package=twang) - Toolkit for weighting and analysis of non-equivalent groups.
- [Matching](https://CRAN.R-project.org/package=Matching) - Multivariate and propensity score matching.
- [tableone](https://CRAN.R-project.org/package=tableone) - Create baseline characteristic tables for observational studies.
- [Emulate Trial](https://CRAN.R-project.org/package=TrialEmulation) - Emulating a target trial using observational data.
- [CohortMethod](https://ohdsi.github.io/CohortMethod/) - OHDSI package for comparative cohort studies.
- [Sentinel System](https://www.sentinelinitiative.org/) - FDA's national electronic system for monitoring medical product safety.
- [PCORnet](https://pcornet.org/) - National patient-centered clinical research network.

## Adaptive Trial Designs

Resources for flexible trial designs that allow modifications based on interim results.

- [rpact](https://CRAN.R-project.org/package=rpact) - Confirmatory adaptive clinical trial design and analysis.
- [BOIN](https://CRAN.R-project.org/package=BOIN) - Bayesian optimal interval design for dose-finding trials.
- [dfcrm](https://CRAN.R-project.org/package=dfcrm) - Dose-finding by continual reassessment method.
- [bcrm](https://CRAN.R-project.org/package=bcrm) - Bayesian continual reassessment method for dose-finding.
- [basket](https://CRAN.R-project.org/package=basket) - Basket trial design and analysis.
- [MAMS](https://CRAN.R-project.org/package=MAMS) - Multi-arm multi-stage trial design.
- [adaptTest](https://CRAN.R-project.org/package=adaptTest) - Adaptive two-stage tests.
- [RARfreq](https://CRAN.R-project.org/package=RARfreq) - Response-adaptive randomization for frequentist approach.
- [FACTS](https://www.berryconsultants.com/software/) - Fixed and adaptive clinical trial simulator.

## Biomarker Analysis

Statistical methods for biomarker discovery, validation, and clinical utility assessment.

- [survcomp](https://CRAN.R-project.org/package=survcomp) - Performance assessment and comparison for survival models.
- [timeROC](https://CRAN.R-project.org/package=timeROC) - Time-dependent ROC curve estimation.
- [riskRegression](https://CRAN.R-project.org/package=riskRegression) - Risk regression models for survival analysis.
- [survAUC](https://CRAN.R-project.org/package=survAUC) - Estimators of prediction accuracy for time-to-event data.
- [cutpointr](https://CRAN.R-project.org/package=cutpointr) - Determine optimal cutpoints for biomarkers.
- [OptimalCutpoints](https://CRAN.R-project.org/package=OptimalCutpoints) - Optimal cutpoint estimation methods.
- [pROC](https://CRAN.R-project.org/package=pROC) - Display and analyze ROC curves.
- [Biomarker](https://CRAN.R-project.org/package=Biomarker) - Assess predictive accuracy of biomarkers.
- [enrichwith](https://CRAN.R-project.org/package=enrichwith) - Methods for enriching models with information.
- [PredictABEL](https://CRAN.R-project.org/package=PredictABEL) - Assessment of risk prediction models.

## Regulatory & Guidelines

Standards and guidelines for biostatistical analysis.

### Regulatory Guidance

- [ICH E9](https://www.ich.org/page/efficacy-guidelines) - Statistical principles for clinical trials guideline.
- [ICH E9(R1)](https://www.ich.org/page/efficacy-guidelines) - Addendum on estimands and sensitivity analysis.
- [FDA Guidance Documents](https://www.fda.gov/regulatory-information/search-fda-guidance-documents) - Statistical guidance for drug and device trials.
- [EMA Guidelines](https://www.ema.europa.eu/en/human-regulatory/research-development/scientific-guidelines/clinical-efficacy-safety/clinical-efficacy-safety-biostatistics) - European Medicines Agency biostatistics guidelines.
- [FDA Real-World Evidence Guidance](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence) - Framework for regulatory decision-making.
- [FDA Adaptive Design Guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/adaptive-design-clinical-trials-drugs-and-biologics) - Guidance for adaptive clinical trial designs.
- [21 CFR Part 11](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application) - Electronic records and signatures compliance.

### Clinical Data Standards

- [CDISC SDTM](https://www.cdisc.org/standards/foundational/sdtm) - Study Data Tabulation Model for regulatory submissions.
- [CDISC ADaM](https://www.cdisc.org/standards/foundational/adam) - Analysis Data Model for statistical analysis.
- [CDISC CDASH](https://www.cdisc.org/standards/foundational/cdash) - Clinical Data Acquisition Standards Harmonization.
- [CDISC ODM](https://www.cdisc.org/standards/data-exchange/odm) - Operational Data Model for data exchange.
- [HL7 FHIR](https://www.hl7.org/fhir/) - Fast Healthcare Interoperability Resources standard.
- [OMOP Common Data Model](https://www.ohdsi.org/data-standardization/) - Standardized data structure for observational research.

### Reporting Guidelines

- [CONSORT Statement](http://www.consort-statement.org/) - Guidelines for reporting randomized trials.
- [CONSORT-AI](https://www.consort-ai.org/) - Extension for clinical trials evaluating AI interventions.
- [STROBE Statement](https://www.strobe-statement.org/) - Guidelines for reporting observational studies in epidemiology.
- [TRIPOD Statement](https://www.tripod-statement.org/) - Transparent reporting of multivariable prediction models.
- [TRIPOD-AI](https://www.tripod-statement.org/tripod-ai/) - Extension for prediction models using AI.
- [SPIRIT Statement](https://www.spirit-statement.org/) - Standard protocol items for clinical trials.
- [PRISMA Statement](http://www.prisma-statement.org/) - Preferred reporting items for systematic reviews and meta-analyses.
- [STARD Statement](https://www.equator-network.org/reporting-guidelines/stard/) - Standards for reporting diagnostic accuracy studies.

## Reproducible Research

Tools for creating reproducible biostatistical analyses.

- [rmarkdown](https://CRAN.R-project.org/package=rmarkdown) - Dynamic documents combining R code, narrative, and results.
- [knitr](https://CRAN.R-project.org/package=knitr) - Elegant, flexible, and fast dynamic report generation.
- [targets](https://CRAN.R-project.org/package=targets) - Pipeline toolkit for reproducible computation at scale.
- [drake](https://CRAN.R-project.org/package=drake) - Data analysis workflow management system.
- [workflowr](https://CRAN.R-project.org/package=workflowr) - Organized, reproducible, and shareable research workflow.
- [Jupyter](https://jupyter.org/) - Interactive notebooks supporting multiple programming languages.
- [here](https://CRAN.R-project.org/package=here) - Simpler way to find project files.
- [renv](https://CRAN.R-project.org/package=renv) - Project-specific R dependency management.
- [Quarto](https://quarto.org/) - Open-source scientific and technical publishing system.
- [Docker](https://www.docker.com/) - Containerization platform for reproducible computational environments.
- [Binder](https://mybinder.org/) - Turn Git repositories into interactive notebooks.

## Learning Resources

### Books

- [Biostatistics for Dummies](https://www.wiley.com/en-us/Biostatistics+For+Dummies-p-9781118553985) - Introductory biostatistics for non-statisticians.
- [Design and Analysis of Clinical Trials](https://www.wiley.com/en-us/Design+and+Analysis+of+Clinical+Trials%3A+Concepts+and+Methodologies%2C+3rd+Edition-p-9781118273161) - Comprehensive guide to clinical trial methodology.
- [Statistical Methods in Medical Research](https://www.wiley.com/en-us/Statistical+Methods+in+Medical+Research%2C+5th+Edition-p-9781119991335) - Peter Armitage's classic textbook on medical statistics.
- [Regression Modeling Strategies](https://link.springer.com/book/10.1007/978-3-319-19425-7) - Frank Harrell's comprehensive guide to statistical modeling.
- [Modern Epidemiology](https://www.wolterskluwer.com/en/solutions/ovid/modern-epidemiology-1229) - Kenneth Rothman's foundational epidemiology text.

### Online Courses

- [Harvard PH525x Data Analysis for Life Sciences](https://www.edx.org/course/data-analysis-for-life-sciences) - Series on biostatistics and data analysis.
- [Coursera Biostatistics Specialization](https://www.coursera.org/specializations/biostatistics) - Johns Hopkins University biostatistics courses.
- [UCLA IDRE Statistics](https://stats.oarc.ucla.edu/) - Excellent tutorials on statistical software and methods.
- [Statistical Rethinking](https://xcelab.net/rm/statistical-rethinking/) - Richard McElreath's Bayesian statistics course.
- [FDA Biostatistics Training](https://www.fda.gov/training-and-continuing-education) - Free training materials from FDA.
- [Stanford Biostats Workshops](https://med.stanford.edu/biostatistics/workshops.html) - Free workshops on advanced biostatistical methods.
- [MIT OpenCourseWare Statistics](https://ocw.mit.edu/courses/mathematics/) - Free MIT statistics courses.
- [Emory Biostatistics MOOC](https://www.sph.emory.edu/academics/biostat/index.html) - Emory's biostatistics resources.

### Websites & Blogs

- [Statistical Modeling, Causal Inference, and Social Science](https://statmodeling.stat.columbia.edu/) - Andrew Gelman's blog.
- [Frank Harrell's Blog](https://www.fharrell.com/) - Statistical Thinking blog by Frank Harrell.
- [Datamethods](https://discourse.datamethods.org/) - Discussion forum for statistical methods.
- [Cross Validated](https://stats.stackexchange.com/) - Statistics Stack Exchange Q&A.
- [The Analysis Factor](https://www.theanalysisfactor.com/) - Resources for applied statistics.

## Journals & Publications

- [Statistics in Medicine](https://onlinelibrary.wiley.com/journal/10970258) - Leading journal for medical statistics.
- [Biometrics](https://academic.oup.com/biometrics) - Journal of the International Biometric Society.
- [Biostatistics](https://academic.oup.com/biostatistics) - Journal focusing on biostatistical methods.
- [Journal of Biopharmaceutical Statistics](https://www.tandfonline.com/toc/lbps20/current) - Focus on pharmaceutical and clinical trial statistics.
- [Epidemiology](https://journals.lww.com/epidem/pages/default.aspx) - Leading journal in epidemiological methods.
- [American Journal of Epidemiology](https://academic.oup.com/aje) - Oxford journal on epidemiologic methods and practice.
- [Clinical Trials](https://journals.sagepub.com/home/ctj) - Journal focused on clinical trial design and analysis.
- [Pharmaceutical Statistics](https://onlinelibrary.wiley.com/journal/15391612) - Statistics applied to pharmaceutical research.

## Community & Organizations

- [American Statistical Association](https://www.amstat.org/) - Professional organization with biostatistics sections.
- [International Biometric Society](https://www.biometricsociety.org/) - Global network of biostatisticians.
- [Society for Clinical Trials](https://www.sctweb.org/) - Professional society for clinical trialists.
- [International Society for Clinical Biostatistics](https://www.iscb.info/) - European focus on clinical biostatistics.
- [International Society for Bayesian Analysis](https://bayesian.org/) - Global Bayesian statistics community.
- [Pharmaceutical Users Software Exchange](https://www.pharmasug.org/) - Community for SAS users in pharma.
- [R/Pharma Conference](https://rinpharma.com/) - Annual conference on R in pharmaceutical industry.
- [PSI](https://www.psiweb.org/) - Statisticians in the Pharmaceutical Industry organization.

## Contribute

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
