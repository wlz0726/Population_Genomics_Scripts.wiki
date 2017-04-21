# PCA
Short for Principal Component Analysis , calculate with `smartpca` in [EIGENSOFT](https://github.com/DReichLab/EIG).  

<br />

## 01.Run.PCA
Run like this: `smartpca -p smartpca.par >smartpca.par.log`.   

Prepare a parameter file `smartpca.par` like this:
```
# input
genotypename: input.ped
snpname:      input.map
indivname:    input.pedind

# output
evecoutname:  PCAout.evec
evaloutname:  PCAout.eigenvalues

# optional parameters
numoutevec:          4
numoutlieriter:      0
altnormstyle:        NO
numoutlierevec:      10
outliersigmathresh:  6
qtmode:              0

# Multi-threading parameters
numthreads:          10

# output EIGENSTRAT files
outputformat:      EIGENSTRAT
genotypeoutname:   input.EIGENSTRAT.geno
snpoutname:        input.EIGENSTRAT.snp
indivoutname:      input.EIGENSTRAT.ind
```
[More](https://github.com/DReichLab/EIG/blob/master/POPGEN/README) parameters of `smartpca`.

<br />

## 02.plot
```
# plot PC1 and PC2
ploteig -i PCAout.evec -c 1:2 -p poplist -o PCAout.plot.xtxt -x
```
[More](https://github.com/DReichLab/EIG/blob/master/POPGEN/README) of `ploteig`.