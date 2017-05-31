[Treemix](https://bitbucket.org/nygcresearch/treemix/wiki/Home)

## 01. build the ML tree
```
treemix -i treemix.input.gz -k 1 -o 02.ML.tree -root AF-YRI,AF-LWK
```

## 02. build the ML graph with migration
```
treemix -i treemix.input.gz -k 1 -m 1 -root AF-YRI,AF-LWK -o 03.treemix.1
treemix -i treemix.input.gz -k 1 -m 2 -root AF-YRI,AF-LWK -o 03.treemix.2
...
treemix -i treemix.input.gz -k 1 -m 10 -root AF-YRI,AF-LWK -o 03.treemix.10
...
```

## 03. plot
```R
source("treemix/treemix-1.12/src/plotting_funcs.R")

# tree
pdf(paste(stem,"tree.pdf",sep="."))
plot_tree(stem,"poporder")
dev.off()

# residual visualization
pdf(paste(stem,"residual.pdf",sep="."))
plot_resid(stem, "poporder")
dev.off()

```

## 04. calculate proportion of the variance in relatedness between populations explained by the model (fraction)
```
perl treemix_fraction.pl 03.treemix.1
perl treemix_fraction.pl 03.treemix.2
perl treemix_fraction.pl 03.treemix.3
...
perl treemix_fraction.pl 03.treemix.10
...
```

## 05. threepop and fourpop analysis
```
# f3 test
treemix-1.12/src/threepop -i treemix.input.gz -k 500 > 04.f3f4.out/04.1.f3.win500
cat 04.f3f4.out/04.1.f3.win500|grep -v Estimating |grep -v nsnp|tr ';' ' '|awk '<-3' > 04.f3f4.out/04.1.f3.win500.negtive
awk '{print }' 04.f3f4.out/04.1.f3.win500.negtive |sort -u > 04.f3f4.out/04.1.f3.win500.negtive.pop

# f4 test
treemix-1.12/src/fourpop -i treemix.input.gz  -k 500 > 04.f3f4.out/04.2.f4.win500
cat 04.f3f4.out/04.2.f4.win500 |grep -v Estimatin|grep -v nsnp |tr ',' ' '|tr ';' ' ' > 04.f3f4.out/04.2.f4.win500.txt
```