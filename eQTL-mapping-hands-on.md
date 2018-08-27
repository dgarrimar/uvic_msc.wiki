## 1. eQTL mapping
### 1.1. Input data and software

To perform eQTL mapping we need gene expression and genotype data from a set of individuals (often _n_ > 100). We may also have covariate (gender, age, inferred covariates, etc.) information. You can have a look at our input files [here](../uvic/data/hands-on/eQTL), derived from the [GEUVADIS project](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3918453/pdf/nihms512974.pdf). In terms of computation, eQTL mapping requires performing thousands of linear regressions, the corresponding hypothesis tests for the _&beta;_ coefficients and a multiple testing correction in a very fast manner. [FastQTL](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4866519/pdf/btv722.pdf), now integrated in [QTLtools](https://qtltools.github.io/qtltools/), is one of the standard methods for eQTL mapping.

Install QTLtools/docker?

### 1.2. Explore input data
?PCA
?Filter genotype and phenotype


### 1.3. eQTL mapping (nominal pass)
Let's run a _nominal_ pass. The command below performs the linear regressions between gene expression and the genotypes of the variants in a window of 1Mb around the TSS of each gene (this can be modified using the option ``--window``). Note we set ``--normal`` to normalize gene expression values (remember linear model assumptions). We use ``--nominal 0.01`` to output only the associations gene-variant with a _p_-value below 0.01. You can use ``--region`` to test only genes in a specific genomic region.

```bash
QTLtools cis --nominal 0.01 --normal --vcf genotypes.chr22.vcf.gz --bed genes.50percent.chr22.bed.gz --cov genes.covariates.pc50.txt.gz --out nominals.txt
```
Check the output file ``nominals.txt``. You can have more information about the output format in [QTLtools documentation](https://qtltools.github.io/qtltools/).



### 1.4. eQTL mapping (permutation pass)
```bash
for j in $(seq 1 16); do
  echo "cis --vcf genotypes.chr22.vcf.gz --bed genes.50percent.chr22.bed.gz --cov genes.covariates.pc50.txt.gz --permute 1000 --normal --chunk $j 16 --out permutations_$j\_16.txt";
done | xargs -P4 -n15 QTLtools
```

