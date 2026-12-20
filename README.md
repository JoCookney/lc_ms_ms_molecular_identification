# Chemically Informed Molecular Structure Identification from LC-MS/MS Spectra

*Mass-Constrained Candidate Retrieval, Spectral Similarity Scoring and Molecular Ranking*

## Project Overview

Molecular structure identification from experimental tandem mass spectrometry (MS/MS) data remains a major challenge in analytical chemistry, metabolomics and natural product discovery.

This project develops a chemically informed computational framework for molecular structure identification, integrating analytical chemistry, cheminformatics, large-scale spectral data processing and molecular candidate ranking.

The methodology establishes an interpretable, non-learning baseline that provides a quantitative foundation for future machine learning-assisted molecular identification approaches.

## Objectives

- Investigate the chemical diversity, experimental characteristics and quality of large-scale MS/MS datasets.
- Develop chemically informed molecular structure standardisation, neutral mass estimation and spectral preprocessing strategies.
- Implement mass-constrained candidate retrieval and fragment-level spectral similarity scoring.
- Investigate multi-spectrum evidence aggregation for molecular identification.
- Evaluate molecular ranking performance through cross-library validation.
- Assess computational efficiency, molecular ranking errors and methodological limitations.

## Dataset

The project uses experimental mass spectral data provided through the [Enveda CASMI 2026 Kaggle competition](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra).

| Dataset characteristic | Value |
|---|---:|
| Training MS/MS spectra | 2,539,608 |
| Unique normalised SMILES | 277,566 |
| Conventional molecular connectivities | 275,810 |
| Unique molecular formulae | 51,291 |
| Spectral libraries | 11 |
| Visible test spectra | 1,213 |
| Visible test molecular identifiers | 400 |

Following molecular structure standardisation and spectral quality filtering, the computational reference library comprised **2,106,355 experimental spectra and 266,865 competition-specific molecular connectivities**.

## Methodology

The molecular identification workflow comprises the following stages:

1. **Exploratory data analysis** — assessment of chemical diversity, spectral library composition, experimental conditions and data quality.
2. **Molecular structure standardisation** — molecular validation, descriptor calculation, stereochemistry removal and tautomer canonicalisation.
3. **Chemically informed preprocessing** — adduct-specific neutral mass estimation, spectral quality filtering and fragment intensity transformation.
4. **Reference library construction** — compact spectral storage, memory-mapped numerical arrays and checkpoint-based processing.
5. **Mass-constrained candidate retrieval** — efficient molecular candidate selection using a sorted theoretical molecular mass index.
6. **Spectral similarity scoring** — mass-tolerant, intensity-weighted cosine similarity with greedy one-to-one fragment matching.
7. **Multi-spectrum evidence aggregation** — integration of complementary fragmentation evidence and connectivity-based molecular candidate ranking.
8. **Validation and error analysis** — assessment of ranking performance, structural similarity, computational requirements and reference library coverage.

## Key Results

Molecular identification performance was evaluated using cross-library validation comprising 1,183 held-out experimental spectra representing 250 molecular connectivities.

| Molecular identification approach | MRR@25 | Top-1 | Top-5 | Top-25 |
|---|---:|---:|---:|---:|
| Mass-only ranking | 0.405541 | 23.2% | 63.2% | 90.8% |
| Maximum spectral similarity ranking | 0.920025 | 87.2% | 97.2% | 100.0% |
| **Multi-spectrum evidence aggregation** | **0.937276** | **90.4%** | **97.6%** | **100.0%** |

The final baseline achieved:

- **MRR@25 of 0.937276**.
- **90.4% Top-1 molecular identification accuracy**.
- **100% Top-25 molecular identification accuracy** within the cross-library validation dataset.
- **86.23% reduction in numerical spectral storage requirements** relative to the original float64 representation.
- Retention of **98.60% of the original summed fragment intensity on average** while retaining approximately 24.89% of fragment peaks in the preprocessing assessment sample.

The reported identification performance reflects internal cross-library validation with complete reference connectivity coverage. It does not represent hidden competition test performance or independent validation on unseen molecular structures.

## Technologies and Computational Tools

| Technology | Application |
|---|---|
| Python | Scientific computing and workflow development |
| RDKit | Cheminformatics, molecular standardisation and structural similarity |
| NumPy | Numerical operations and spectral representations |
| pandas | Data processing and statistical analysis |
| PyArrow | Memory-efficient Parquet data processing |
| Numba | Just-in-time compilation and spectral matching |
| Matplotlib and Seaborn | Scientific visualisation |
| Kaggle API | Experimental dataset acquisition |
| Google Colab | Computational environment |

## Notebook

The complete methodology, implementation, results and scientific discussion are presented in the accompanying Jupyter notebook:

[Open the molecular identification notebook](./lc-ms-ms-molecular-identification.ipynb)

The notebook contains:

1. Introduction and project objectives
2. Environment setup
3. Data acquisition and verification
4. Exploratory data analysis
5. Data preprocessing and feature engineering
6. Molecular candidate retrieval and baseline ranking
7. Final conclusions and scientific discussion
8. Methodological limitations and future research directions
9. References and acknowledgements

## Reproducibility

The workflow was developed and executed in Google Colab using a CPU-based computational environment with approximately 12.67 GB of RAM.

To reproduce the analysis:

1. Obtain authorised access to the competition dataset through Kaggle.
2. Download or open the Jupyter notebook in Google Colab.
3. Configure your Kaggle API token in Colab Secrets using the name `KAGGLE_API_TOKEN`.
4. Execute the notebook sequentially, starting with the environment setup section.

The notebook includes dependency installation, data acquisition, reference library construction, numerical verification, validation and inference procedures.

Competition datasets, individual spectral records and generated reference library artifacts are not distributed within this repository. Selected individual-record outputs have been omitted from the publication notebook in accordance with data-sharing considerations.

## Limitations and Future Directions

The principal limitation of the developed approach is its dependence on reference library coverage.

Future research could investigate:

- Expansion of molecular and experimental spectral reference libraries.
- Improved discrimination between structurally related molecular candidates.
- Instrument-aware and chemically informed spectral similarity.
- Independent validation and identification confidence estimation.
- Machine learning-assisted candidate ranking.
- Molecular fingerprint and fragmentation spectrum prediction.

The current implementation does not require a trained machine learning model.

## Data Source and Acknowledgements

This independent project was developed using the dataset and scientific framework provided by the Enveda CASMI 2026 Kaggle competition.

- [Competition website](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra)
- [Official evaluation metric](https://www.kaggle.com/code/metric/casmi-mean-reciprocal-rank)
- [Competition rules](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra/rules)

Full scientific references and acknowledgements are provided in Section 9 of the notebook.

## Author

**Joanna Cookney, PhD**

Chemistry | Materials Science | Scientific Computing | Data Science | Artificial Intelligence

[LinkedIn](https://www.linkedin.com/in/joannacookney) | [GitHub](https://github.com/JoCookney)
