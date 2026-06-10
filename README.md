# VOC Descriptor Database for Biomass Combustion Research

## Description

This repository contains a physicochemical descriptor database of volatile organic compounds (VOCs) reported in biomass combustion emissions. The dataset was developed to support descriptor-space analysis, principal component analysis (PCA), hierarchical clustering, and clustering-based pseudo-speciation of combustion-related VOCs.

The database was created as part of the research presented in:

**Toward AI-assisted interpretation of total volatile organic compound signals from combustion processes: exploratory machine learning and clustering-based pseudo-speciation**

## Dataset

### File

`VOC_database_final.csv`

### Content

The dataset contains approximately 100 VOCs commonly reported in biomass combustion emissions and includes selected molecular and physicochemical descriptors used for multivariate analysis.

Typical descriptors include:

* Molecular weight (MW)
* Boiling point (BP)
* LogP (octanol-water partition coefficient)
* Topological Polar Surface Area (TPSA)
* Oxygen-to-carbon ratio (O/C)
* Aromaticity-related descriptors
* Ring count
* Double Bond Equivalent (DBE)
* Additional molecular descriptors used in PCA and clustering analyses

## Purpose

The dataset was assembled to:

1. Characterize the physicochemical diversity of biomass-combustion VOCs.
2. Explore descriptor-space organization of combustion-related compounds.
3. Identify representative VOC groups using unsupervised learning techniques.
4. Support the development of a clustering-based pseudo-speciation framework for interpretation of total VOC (TVOC) signals.
5. Facilitate future integration of descriptor-based information with machine-learning approaches for VOC monitoring and interpretation.

## Methodological Use

The dataset was used for:

* Principal Component Analysis (PCA)
* Hierarchical Clustering Analysis (HCA)
* Descriptor-space visualization
* Identification of representative VOC classes
* Computational selection of descriptor-diverse reference mixtures

The resulting descriptor-space organization was intended to provide an intermediate interpretation layer between bulk TVOC measurements and detailed chemical speciation.

## Data Source

Compounds included in the database were selected based on literature reports describing VOC emissions from biomass combustion, thermochemical conversion processes, and related atmospheric emission studies.

Physicochemical descriptors were obtained from publicly available chemical databases and cheminformatics resources.

## Citation

If you use this dataset, please cite:

Szramowiat-Sala, K., et al.

*Toward AI-assisted interpretation of total volatile organic compound signals from combustion processes: exploratory machine learning and clustering-based pseudo-speciation.*

## License

This dataset is provided for academic and research purposes.

Recommended license: **CC BY 4.0 International**.

## Contact

Dr. Katarzyna Szramowiat-Sala
AGH University of Krakow
Faculty of Energy and Fuels
Krakow, Poland
katarzyna.szramowiat@agh.edu.pl
