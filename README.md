# Fasting and tamoxifen in breast cancer: a reproduction

This project reproduces the computational analyses of Padrão et al., Nature, 2025.
DOI: 10.1038/s41586-025-09869-0

First goal: Figure 3a, comparing TMX with TMX + Fasting.
## Data

Gene counts from the mouse tumours, GEO accession GSE260485. To download them, run this from the project folder:

```
mkdir -p data/raw
curl -f -L -o data/raw/GSE260485_MCF7_xenografts_genecounts.txt.gz https://ftp.ncbi.nlm.nih.gov/geo/series/GSE260nnn/GSE260485/suppl/GSE260485_MCF7_xenografts_genecounts.txt.gz
```