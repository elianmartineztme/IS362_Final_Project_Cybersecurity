
# Analyzing Cybersecurity Vulnerabilities and Severity Levels

## Author

Elian Martinez  
CUNY School of Professional Studies  
IS 362 
Professor Larry Cohen  
Fall 2026

## Project Overview

This project investigates cybersecurity vulnerability trends between 2022 and 2025 using publicly available cybersecurity data. The objective is to understand how vulnerability publications, severity levels, and known exploitation can support cybersecurity risk prioritization.

## Data Sources

* National Vulnerability Database (NVD): Vulnerability records and CVSS severity scores.
* CISA Known Exploited Vulnerabilities Catalog: Vulnerabilities with documented evidence of exploitation.
* FIRST CVSS v3.1 Specification: Official severity classification thresholds.

## Methodology

The project includes:

* Data acquisition through a public API and external datasets.
* Web scraping and severity classification validation.
* Data cleaning, transformation, and aggregation using pandas.
* Relational database analysis using SQLite and SQL.
* Statistical analysis using SciPy.
* Data visualizations using Matplotlib.
* Dataset integrity verification using SHA256 hashing.

## Key Findings

* The analysis included 141,991 valid vulnerability records.
* Annual vulnerability publications increased by 92.04% between 2022 and 2025.
* Approximately 51.37% of scored vulnerabilities were classified as High or Critical.
* Critical vulnerabilities appeared in the CISA catalog at approximately 9.49 times the rate of Medium vulnerabilities.
* Statistical testing identified a significant association between severity and known exploitation, although the effect size was very weak.

These findings suggest that severity scores are useful for cybersecurity risk prioritization but should be combined with exploitation intelligence and additional contextual information.

## Reproducing the Analysis

1. Download or clone this repository.
2. Preserve the original directory structure, including the data folder.
3. Open S362_Final_Project_Cybersecurity.ipynb in Jupyter Notebook or JupyterLab.
4. Ensure Python, pandas, NumPy, Matplotlib, and SciPy are available.
5. Restart the kernel and run all notebook cells in order.

The repository includes preserved dataset snapshots to support reproducibility without requiring the original datasets to be downloaded again.

The dataset manifest contains SHA256 checksums used to verify dataset integrity.

## Data Source References

* NVD: https://nvd.nist.gov/
* CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
* FIRST CVSS v3.1: https://www.first.org/cvss/v3.1/specification-document

## Conclusion

Effective vulnerability management requires more than severity scores alone. Combining vulnerability severity, documented exploitation, and statistical evidence provides a more informed approach to cybersecurity risk prioritization.

This project was completed for academic purposes as part of the IS 362 course at CUNY SPS.
