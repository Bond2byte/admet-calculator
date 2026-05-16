# ADMET Calculator

## What it does
Calculates ADMET (Absorption, Distribution, Metabolism,
Excretion, Toxicity) properties for drug molecules using
RDKit. Applies Lipinski Ro5 filter, GI absorption
prediction, BBB penetration, and Veber rule checks.
Generates Morgan fingerprints for ML readiness.

## Libraries Used
- RDKit (cheminformatics)
- Pandas (data manipulation)
- Seaborn & Matplotlib (visualization)
- NumPy (numerical computing)

## How to Run
1. Open the .ipynb file in Google Colab
2. Run all cells (Runtime → Run All)
3. Results saved as admet_results.csv

## Output
- ADMET property table for 10 drug molecules
- Molecular structure grid
- MW bar chart
- LogP vs TPSA scatter plot
- Property heatmap
- Drug-likeness filter summary

## About
Built by Manu | MSc Organic Chemistry
Transitioning into Cheminformatics /
Computational Drug Discovery
