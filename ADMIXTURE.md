# ADMIXTURE
need prune with plink `--indep-pairwise 50 5 0.5` like this  
```
plink --file input --indep-pairwise 50 5 0.5 --out tmp
plink --file input --extract tmp.prune.in --recode --out output 
```