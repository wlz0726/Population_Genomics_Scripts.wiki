Welcome to the Population_Genomics_Scripts wiki!
# PCA
Principal components analysis

<br />

# ADMIXTURE
need prune with plink `--indep-pairwise 50 5 0.5`
```
plink --file input --indep-pairwise 50 5 0.5 --out out1
plink --file input --extract out1.prune.in --recode --out out2 
# --transpose
```