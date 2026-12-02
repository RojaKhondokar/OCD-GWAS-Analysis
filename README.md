# OCD GWAS Analysis

## Project Overview

This project identifies genome-wide significant single-nucleotide polymorphisms (SNPs) associated with obsessive-compulsive disorder (OCD) and investigates their potential functional and biological significance using publicly available GWAS summary statistics.

## Research Question

Which genetic variants show genome-wide significant associations with OCD, and what are their predicted functional consequences?

## Dataset

- **Source:** Psychiatric Genomics Consortium (PGC), Strom et al. (2025)
- **Dataset:** `daner_OCD_full_wo23andMe_190522.gz`
- **OCD cases:** 23,493
- **Controls:** 1,114,613
- **Variant records:** 6,791,632
- **Reference genome:** GRCh37
- **Data access:** https://www.med.unc.edu/pgc/download-results/

The publicly available dataset excludes 23andMe data.

## Tools and Methods

The analysis was conducted in Google Colab using Python.

### Software and Libraries

- Python 3.13.18
- pandas 2.2.3
- NumPy 2.4.6
- Matplotlib 3.10.0
- SciPy 1.16.3
- NCBI dbSNP
- Ensembl Variant Effect Predictor (VEP)
- GTEx Analysis Release V10

### Analytical Workflow

1. Dataset inspection and quality control.
2. Identification of genome-wide significant SNPs (P < 5 × 10⁻⁸).
3. Generation of Manhattan and Q-Q plots.
4. Calculation of the genomic inflation factor.
5. Comparison with published GWAS findings.
6. Functional annotation using NCBI dbSNP and Ensembl VEP.
7. Investigation of expression and splicing associations using GTEx.
8. Literature-based biological interpretation of TSNARE1.

## Results

Three SNPs passed the genome-wide significance threshold.

| SNP | Chromosome | P-value | Odds ratio | Gene | Consequence |
|---|---|---|---|---|---|
| rs13262595 | 8 | 6.902 × 10⁻¹⁰ | 1.06705 | TSNARE1 | Intronic |
| rs4129585 | 8 | 9.990 × 10⁻¹⁰ | 1.06599 | TSNARE1 | Intronic |
| rs10098073 | 8 | 2.992 × 10⁻⁸ | 0.94195 | TSNARE1 | Intronic |

The genomic inflation factor was λGC = 1.1882.

The strongest associated SNP, rs13262595, was also reported as a lead SNP by Strom et al. (2025).

Ensembl VEP classified all three SNPs as intronic variants with a predicted impact of MODIFIER.

GTEx V10 analysis of rs13262595 identified two TSNARE1 expression associations in non-brain tissues and seven TSNARE1 splicing associations across five brain tissue categories:

- Hippocampus
- Cerebellum
- Hypothalamus
- Cerebellar hemisphere
- Nucleus accumbens

These findings suggest a potential mechanism involving RNA processing, although causality cannot be established.

## Repository Contents

### Computational Analysis and Figures

- `OCD_GWAS_Analysis.ipynb` — Complete computational workflow and saved outputs.
- `OCD_significant_SNPs.csv` — Genome-wide significant SNPs.
- `OCD_Manhattan_Plot.png` — Manhattan plot.
- `OCD_QQ_Plot.png` — Q-Q plot.

### Supporting Data and Results

- `published_gwas_comparison.csv` — Comparison with published GWAS findings.
- `2026-12-01-21-17_VEP.tsv.gz` — Original Ensembl VEP annotations.
- `VEP_annotation_summary.csv` — Summarized functional annotations.
- `rs13262595_eQTL.csv` — Original GTEx expression associations.
- `rs13262595_sQTL.csv` — Original GTEx splicing associations.
- `TSNARE1_eQTL_summary.csv` — Filtered TSNARE1 expression associations.
- `TSNARE1_brain_sQTL_summary.csv` — Filtered TSNARE1 brain splicing associations.

### Documentation

- `README.md` — Project overview and reproducibility instructions.
- `ai_usage.md` — Documentation of AI assistance.
- `environment.yml` — Software dependencies and versions for computational reproducibility.

## Reproducing the Analysis

1. Download the original GWAS summary statistics from the PGC website.
2. Open `OCD_GWAS_Analysis.ipynb` in Google Colab.
3. Upload the GWAS dataset into the Colab environment.
4. Ensure the dataset path matches the uploaded filename.
5. Run the notebook cells sequentially.
6. Upload the original VEP and GTEx supporting files from this repository when prompted.
7. Run the remaining cells to reproduce the functional annotation summaries.

The original GWAS dataset is not included in this repository because of its large file size.

## Limitations

The public GWAS dataset excludes 23andMe participants. Comparison with the original publication does not constitute independent replication. The three significant SNPs have not been established as statistically independent association signals.

GTEx analysis was restricted to the lead SNP, rs13262595. Associations with gene expression and RNA splicing do not establish a causal relationship with OCD. Experimental validation and formal linkage disequilibrium analysis were outside the scope of this project.

## Conclusion

Three genome-wide significant OCD-associated SNPs were identified within TSNARE1. Functional annotation and GTEx findings support further investigation of potential RNA-processing mechanisms and their relevance to neuronal function and OCD susceptibility.

## References and Data Sources

- Strom et al. (2025). https://doi.org/10.1038/s41588-025-02189-z
- Plooster et al. (2021). https://doi.org/10.1523/JNEUROSCI.0556-21.2021
- Wahbeh et al. (2024). https://pubmed.ncbi.nlm.nih.gov/38187620/
- https://doi.org/10.1038/srep03075
- Psychiatric Genomics Consortium: https://www.med.unc.edu/pgc/download-results/
- NCBI dbSNP: https://www.ncbi.nlm.nih.gov/snp/
- Ensembl VEP: https://www.ensembl.org/
- GTEx Portal: https://www.gtexportal.org/

## AI Usage

AI assistance was used for project planning, programming, troubleshooting, scientific interpretation, and report preparation. Further details are provided in `ai_usage.md`.
