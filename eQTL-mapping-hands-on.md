## 1. eQTL mapping
### 1.1. Input data and software

To perform eQTL mapping we need gene expression and genotype data from a set of individuals (often _n_ > 100). We may also have covariate (gender, age, inferred covariates, etc.) information. You can have a look at our input files [here](../uvic/data/hands-on/eQTL), derived from the [GEUVADIS project](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3918453/pdf/nihms512974.pdf). In terms of computation, eQTL mapping requires performing thousands of linear regressions, the corresponding hypothesis tests for the _&beta;_ coefficients and a multiple testing correction in a very fast manner. [FastQTL](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4866519/pdf/btv722.pdf), now integrated in [QTLtools](https://qtltools.github.io/qtltools/), is one of the standard methods for eQTL mapping.

Install QTLtools/docker?

### 1.2. Explore input data
?PCA
?Filter genotype and phenotype
?Learn covariates


### 1.3. eQTL mapping (nominal pass)
Let's run a _nominal_ pass. The command below performs the linear regressions between gene expression and the genotypes of the variants in a window of 1Mb around the TSS of each gene (this can be modified using the option ``--window``). Note we set ``--normal`` to normalize gene expression values (remember linear model assumptions!). We use ``--nominal 0.01`` to output only the associations gene-variant with a _p_-value below 0.01. You can use ``--region`` to test only genes in a specific genomic region.

```bash
QTLtools cis --vcf genotypes.chr22.vcf.gz --bed genes.50percent.chr22.bed.gz --cov genes.covariates.pc50.txt.gz --nominal 0.01 --normal --out nominals.txt 
```
Check the output file ``nominals.txt``. You can have a look at [QTLtools documentation](https://qtltools.github.io/qtltools/) to understand better the output format. 

?You can redirect the standard output to a log file using ">".
? QQplot
? Genes with QTLs?
? LD check? / LD plot?
? eQTL mapping for the 4 different populations

We now have a _p_-value for each genotype-phenotype association. However, we have to deal with the multiple testing problem at two levels: multiple genotypes tested for each phenotype, and ii) multiple phenotypes tested genome-wide. We will use permutations to correct for the former, and FDR to correct for the latter (review our [slides]()).

### 1.4. eQTL mapping (permutation pass)
Let's run now a _permutation_ pass. This command performs _P_ permutations (1000 in this example) of the phenotypes and carries out linear regressions on the permuted data analogously to the nominal pass.

```bash
QTLtools cis --vcf genotypes.chr22.vcf.gz --bed genes.50percent.chr22.bed.gz --cov genes.covariates.pc50.txt.gz --permute 1000 --normal --out permutations.txt
```
___Tip:___ You can go faster if you paralelize it ;)
```bash
for j in $(seq 1 16); do
  echo "cis --vcf genotypes.chr22.vcf.gz --bed genes.50percent.chr22.bed.gz --cov genes.covariates.pc50.txt.gz --permute 1000 --normal --chunk $j 16 --out permutations_$j\_16.txt"
done | xargs -P4 -n15 QTLtools
cat permutations_*.txt > permutations.txt; rm permutations_*.txt 
```
Check the output file ``permutations.txt``. Have a look at [QTLtools documentation](https://qtltools.github.io/qtltools/) to understand better the output format. 
