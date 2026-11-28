# UAMP
### Machine Learning-Based Gastric Cancer Discrimination Using Upregulated Allergen-Like Microbial Proteins

<p align="center">
  <strong>Metaproteomics · Machine Learning · Bioinformatics · Explainable AI</strong>
</p>

<p align="center">
  <a href="https://github.com/arman-daliri/UAMP">
    <img src="https://img.shields.io/badge/Project-UAMP-blue?style=for-the-badge" alt="UAMP">
  </a>
  <img src="https://img.shields.io/badge/Conference-ICBME%202026-purple?style=for-the-badge" alt="ICBME 2026">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Status-Accepted-success?style=for-the-badge" alt="Accepted">
</p>

---

## Overview

**UAMP** is a research project investigating the potential of upregulated allergen-like microbial proteins as molecular signatures for gastric cancer discrimination.

This project introduces an integrated **metaproteomics and machine learning framework** to identify microbial proteins with predicted allergen-like properties, characterize their differential abundance in gastric cancer, and evaluate their ability to distinguish cancer samples from healthy controls.

By combining protein sequence-based allergenicity prediction, statistical analysis, machine learning, and explainable artificial intelligence, this study explores an underinvestigated aspect of host–microbiome interactions in gastric cancer.

The proposed framework evaluates three complementary allergenicity prediction tools and five machine learning architectures to investigate the discriminatory potential of microbial protein profiles.

**The manuscript has been accepted for presentation at ICBME 2026.**

## Research Highlights

- **3,790** microbial proteins evaluated for allergen-like properties.
- **996** proteins identified as allergen-like using consensus majority voting.
- **33** allergen-like proteins identified as significantly upregulated in gastric cancer.
- **5** machine learning architectures evaluated.
- **0.8171 AUC** achieved by WHFDL on the independent test set.
- **SHAP and LIME** employed for model interpretability.

## Methodology

The research framework consists of four main stages.

### 1. Metaproteomic Data Preprocessing

Metaproteomic profiles were integrated across multiple cohorts to construct a unified dataset.

The preprocessing pipeline included:

- Quality control and removal of proteins with insufficient identification.
- Missing-value imputation using a Variational Autoencoder (VAE) within the PIMMS framework.
- Independent imputation of each cohort to prevent data leakage.
- Integration of imputed datasets based on shared proteins.
- Evaluation of batch-effect correction methods using the scIB framework.
- Selection of ComBat for batch-effect correction while preserving biological information.
- Removal of host-derived proteins to retain microbial features.

### 2. Allergen-Like Microbial Protein Identification

A consensus-based majority-voting strategy was implemented to identify microbial proteins with predicted allergen-like properties.

Three complementary prediction tools were employed:

| Prediction tool | Predicted allergens |
|---|---:|
| AllergenAI | 470 |
| AlgPred 2.0 | 1,343 |
| DeepAlgPro | 1,335 |
| **Consensus majority voting** | **996** |

A protein was classified as allergen-like when the majority of the three prediction models supported its allergenic potential.

The resulting 996 proteins were subsequently investigated for differential abundance between gastric cancer and healthy samples.

### 3. Differential Abundance Analysis

A nonparametric Wilcoxon rank-sum test was applied to investigate differences in protein abundance between cancer and healthy groups.

Multiple-testing correction was performed using the Benjamini–Hochberg procedure.

The analysis identified **33 cancer-upregulated allergen-like microbial proteins**.

Among these proteins, the following candidates exhibited the strongest upregulation:

- `D1BP93_VEIPT`
- `F3B2V5_9FIRM`

The differential abundance analysis was supported by:

- Boxplots
- Volcano plots
- Hierarchically clustered heatmaps
- Bubble plots

### 4. Machine Learning and Explainable AI

Five machine learning architectures were evaluated to investigate the discriminatory potential of allergen-like microbial protein profiles:

| Model | Description |
|---|---|
| CNN | Convolutional Neural Network |
| WHFDL | World Hyper-Heuristic and Fuzzy Deep Learning |
| FDNN | Fuzzy Deep Neural Network |
| FAE | Fractal Autoencoder |
| NF-RVFL | Neuro-Fuzzy Random Vector Functional Link |

The classification dataset consisted of **360 samples**, including:

- 240 healthy samples
- 120 gastric cancer samples
- 996 allergen-like microbial protein features

Model evaluation included accuracy, class-specific precision, recall, F1-score, and five-fold and ten-fold cross-validation.

To improve model transparency, two complementary explainability approaches were employed:

- **SHAP:** Global feature attribution and identification of influential protein features.
- **LIME:** Local explanations of individual model predictions.

---

## Experimental Results

### Independent Test Set Performance

WHFDL demonstrated the most balanced classification performance on the independent test set.

| Metric | WHFDL |
|---|---:|
| Accuracy | 0.76 |
| Sensitivity | 0.89 |
| Specificity | 0.64 |
| AUC | 0.8171 |

The confusion matrix showed:

| | Predicted Healthy | Predicted Cancer |
|---|---:|---:|
| Actual Healthy | 23 | 13 |
| Actual Cancer | 4 | 32 |

These results indicate that WHFDL achieved high sensitivity for gastric cancer detection, although its specificity suggests room for improvement in reducing false-positive predictions.

### Cross-Validation Performance

| Model | 5-Fold CV | 10-Fold CV |
|---|---:|---:|
| CNN | 0.69 | 0.66 |
| WHFDL | 0.77 | 0.79 |
| FDNN | 0.80 | 0.77 |
| FAE | 0.77 | 0.80 |
| NF-RVFL | **0.82** | 0.78 |

NF-RVFL achieved the highest five-fold cross-validation accuracy, while WHFDL demonstrated the most balanced independent test performance.

### Model Interpretability

SHAP and LIME analyses identified influential microbial protein features contributing to model predictions.

Among the features highlighted by SHAP were:

- `A0A7W4HJV8_9BACT`
- `D6GSY8_FILAD`
- `A0A2G6QS19_9SPIR`

LIME provided complementary sample-specific explanations, highlighting the contributions of individual protein features to specific predictions.

---

## Repository Structure

```text
UAMP/
│
├── ICBME_6sept/
│   ├── Evaluation.ipynb
│   ├── Explainability_WHFDL.ipynb
│   └── Differential_Allergen_Analysis.ipynb
│
├── LICENSE
├── requirements.txt
└── README.md
```

The repository contains three primary Jupyter notebooks:

| Notebook | Description |
|---|---|
| `Evaluation.ipynb` | Training, evaluation, and comparison of five machine learning models |
| `Explainability_WHFDL.ipynb` | SHAP and LIME-based interpretation of WHFDL predictions |
| `Differential_Allergen_Analysis.ipynb` | Differential abundance analysis and generation of statistical visualizations |

*Note: The directory layout above describes the intended project organization. Check the actual paths in the repository when running the notebooks.*

---

## Installation

Clone the repository:

```bash
git clone https://github.com/arman-daliri/UAMP.git
cd UAMP
```

Create and activate a virtual environment:

**Linux / macOS**

```bash
python -m venv env
source env/bin/activate
```

**Windows**

```bash
python -m venv env
env\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Data Availability

The analysis requires the following input files:

| File | Description | Required by |
|---|---|---|
| `mRMR_30f.csv` | mRMR-selected protein feature dataset | Evaluation and explainability notebooks |
| `adata_ranked_proteins.h5ad` | Ranked protein abundance dataset | Differential abundance analysis |

Expected directory structure:

```text
data/
├── mRMR_30f.csv
└── H5AD/
    └── adata_ranked_proteins.h5ad
```

**Important:** Input datasets are not included in the Git repository. Users must obtain the required data through the relevant data source and place the files in the expected directories before running the notebooks.

If the data are stored elsewhere, configure the `DATA_DIR` environment variable as needed.

## Running the Notebooks

Launch Jupyter Notebook from the project root:

```bash
jupyter notebook
```

Navigate to the corresponding notebook and execute its cells.

For reproducible execution, ensure that the required input files are available and that the notebook paths match your local directory structure.

The notebooks generate model evaluation outputs, explainability visualizations, and differential abundance figures.

---

## Conference Presentation

This research has been accepted for presentation at:

**The 33rd National and 11th International Iranian Conference on Biomedical Engineering (ICBME 2026)**

- **Date:** November 18–19, 2026
- **Venue:** Isfahan University of Technology, Isfahan, Iran
- **Supported by:** Iranian Society of Biomedical Engineering

---

## Publication Information

**Title:** ML-Based Gastric Cancer Discrimination Using Upregulated Allergen-Like Microbial Proteins

**Conference:** The 33rd National and 11th International Iranian Conference on Biomedical Engineering (ICBME 2026)

**Authors:**
- Narges Ghahremani
- Parastoo Ghazanfari
- Pedram Khalaj
- Arman Daliri (Corresponding Author)

**Institution:** Department of Computer Engineering, Karaj Branch, Islamic Azad University, Karaj, Iran.

**Corresponding Author:** Arman Daliri

**ORCID:** [0000-0002-0398-3052](https://orcid.org/0000-0002-0398-3052)

---

## Citation

If you use this repository or build upon this research, please cite the following work:

```text
Ghahremani, N., Ghazanfari, P., Khalaj, P., and Daliri, A.
"ML-Based Gastric Cancer Discrimination Using Upregulated
Allergen-Like Microbial Proteins."

The 33rd National and 11th International Iranian Conference
on Biomedical Engineering (ICBME 2026), 2026.
```

## License

This project is distributed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Disclaimer

This project is intended for academic and research purposes. The reported machine learning results demonstrate the discriminatory potential of allergen-like microbial protein profiles and should not be interpreted as evidence of clinical diagnostic validity.

The identified proteins represent potential candidates for further biological investigation, functional validation, and future biomarker research.

---

<p align="center">
  <strong>UAMP — Exploring Microbial Protein Signatures for Gastric Cancer Research</strong>
  <br>
  <sub>Metaproteomics × Machine Learning × Explainable Artificial Intelligence</sub>
</p>
