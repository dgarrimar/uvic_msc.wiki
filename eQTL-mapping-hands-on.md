## 1. eQTL mapping
### 1.1. Input data and software

To perform eQTL mapping we need gene expression and genotype data from a set of individuals (often _n_ > 100). We may also have covariate (gender, age, inferred covariates, etc.) information. You can have a look at our input files [here](../uvic/data/hands-on/eQTL), derived from the [GEUVADIS project](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3918453/pdf/nihms512974.pdf). In terms of computation, eQTL mapping requires performing thousands of linear regressions, the corresponding hypothesis tests for the _&beta;_ coefficients and a multiple testing correction in a very fast manner. [FastQTL](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4866519/pdf/btv722.pdf), now integrated in [QTLtools](https://qtltools.github.io/qtltools/), is one of the standard methods for eQTL mapping.

Install QTLtools/docker?

### 1.2. Explore input data
?PCA
?Filter genotype and phenotype


### 1.3. eQTL mapping (nominal pass)
Let's run a _nominal_ pass. This command subsets the genes in the genomic region of interest (i.e. chr22:17000000-18000000), the variants in a window of 1Mb around their TSS and performs the linear regressions. Note we set ``--normal`` to normalize gene expression values (remember linear model assumptions). ``--nominal 0.01`` outputs only the associations gene-variant with a _p_-value below 0.01.

```bash
QTLtools cis --nominal 0.01 --normal --region chr22:17000000-18000000 --normal --vcf genotypes.chr22.vcf.gz --bed genes.50percent.chr22.bed.gz --cov genes.covariates.pc50.txt.gz --out nominals.txt
```




### 1.4. eQTL mapping (permutation pass)
