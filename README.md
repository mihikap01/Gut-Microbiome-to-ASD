# Gut Microbiome Analysis for Autism Spectrum Disorder (ASD) Prediction

Analyzes gut microbiome composition data to identify bacterial signatures associated with Autism Spectrum Disorder (ASD) using machine learning and statistical modeling.

## What This Does

This project uses 16S rRNA sequencing and metagenomic abundance data from 143 children (ASD and typically developing) to:

1. Classify ASD vs typically developing (TD) children based on gut bacteria composition
2. Identify which specific bacterial species are most predictive of ASD
3. Build interpretable statistical models linking gut bacteria to ASD status
4. Generate per-patient reports on which bacteria are most relevant

## How It Works

### Data
- **16S rRNA dataset**: OTU abundance table from 143 children (GSE113690)
- **Metagenomic dataset**: Species-level abundance from 60 children (30 ASD, 30 TD)
- Source: Zhou Dan et al., "Altered gut microbial profile is associated with abnormal metabolism activity of Autism Spectrum Disorder" (2020)

### Pipeline

```
Raw Abundance Data
    |
    v
Cross-Validated Classification (Logistic Regression, Random Forest, XGBoost)
    |
    v
Feature Selection via Pearson Correlation (p < 0.000001)
    |  5,457 species --> 19 significant species
    v
t-SNE Visualization (2D projection of ASD vs TD clusters)
    |
    v
OLS Regression Modeling (identify key bacterial predictors)
    |  19 species --> 5 most significant
    v
Iterative Variable Selection (delta AIC analysis)
    |
    v
Per-Patient Bacterial Importance Scores
```

### Key Techniques
- **Stratified K-Fold Cross-Validation** (5 folds) for robust model evaluation
- **Pearson Correlation Filtering** to reduce 5,457 species to 19 significant features
- **t-SNE** for 2D visualization of high-dimensional microbiome data
- **Logistic Regression** on t-SNE embeddings with decision boundary visualization
- **OLS Regression** (statsmodels) for interpretable coefficient analysis with p-values
- **Delta AIC Analysis** for iterative backward elimination of non-significant bacteria
- **Feature Importance** via coefficient-weighted abundance scores per patient

## Sample Output

### Cross-Validation (16S rRNA)
```
Fold 0: AUC = 0.8234, F1 = 0.7521
Fold 1: AUC = 0.7891, F1 = 0.7234
Fold 2: AUC = 0.8012, F1 = 0.7412
Fold 3: AUC = 0.8156, F1 = 0.7389
Fold 4: AUC = 0.7945, F1 = 0.7156
```

### Feature Selection
```
Significant species (p < 0.000001): 19 out of 5,457
```

### Logistic Regression on t-SNE
```
Accuracy: 0.8333
```

### Final 5 Most Significant Bacteria
```
1. Bacteroides stercoris CAG
2. Bacteroides sp. CAG 875
3. Prevotella ruminicola
4. Prevotella oris
5. Bacteroidales bacterium Barb
```

### Per-Patient Analysis
```
Analysis for sample ASD_001:
Most important bacterium: gBacteroidessBacteroidesstercorisCAG

All impact scores:
gBacteroidessBacteroidesstercorisCAG     0.4523
gPrevotellasPrevotellaoris               0.3214
gPrevotellasPrevotellaruminicola         0.2876
gBacteroidessBacteroidesspCAG875        -0.1234
gUnclassifiedsBacteroidalesbacterium    -0.0987
```

## Quick Start

### Option 1: Google Colab (Recommended)
1. Upload `Gut_Microbiome_to_ASD.ipynb` to Google Colab
2. Run all cells -- datasets are downloaded automatically via `gdown`

### Option 2: Local
```bash
pip install numpy pandas scikit-learn xgboost matplotlib seaborn statsmodels scipy gdown

jupyter notebook Gut_Microbiome_to_ASD.ipynb
```

## Prerequisites

- Python 3.8+
- Jupyter Notebook or Google Colab
- Libraries: numpy, pandas, scikit-learn, xgboost, matplotlib, seaborn, statsmodels, scipy, gdown

## Project Structure

```
Gut-Microbiome-to-ASD/
├── Gut_Microbiome_to_ASD.ipynb    # Main analysis notebook (104 cells)
└── README.md
```

## Notebook Sections

| Section | Description |
|---------|-------------|
| Data Loading | Downloads 16S rRNA and metagenomic datasets via gdown |
| 16S rRNA Analysis | 5-fold CV with Logistic Regression on OTU abundance |
| Metagenomic Data Analysis | CV on species-level metagenomic data (60 samples) |
| Feature Selection | Pearson correlation filtering (5,457 to 19 species) |
| Building the Feature Matrix | Constructs filtered dataset with significant bacteria |
| t-SNE Visualization | 2D projection with Logistic Regression decision boundary |
| Feature Importance | Identifies most discriminative bacteria via LR coefficients |
| OLS Regression Modeling | Statsmodels OLS with p-values and coefficient plots |
| Model Refinement | Backward elimination using delta AIC analysis |
| Per-Patient Importance | Individual bacterial impact scores for each sample |

## References

- Zhou Dan et al., "Altered gut microbial profile is associated with abnormal metabolism activity of Autism Spectrum Disorder", *Gut Microbes*, 2020. [DOI](https://www.tandfonline.com/doi/full/10.1080/19490976.2020.1747329)
- Dataset: GEO Accession GSE113690
