## 1. eQTL mapping
### 1.1. Input data and software

To perform eQTL mapping we need gene expression and genotype data from a set of individuals (often _n_ > 100). We may also have covariate (gender, age, etc.) information. You can have a look at our input files [here](../). In terms of computation, eQTL mapping requires performing thousands of linear regressions, the corresponding hypothesis tests for the _&beta;_ coefficients and a multiple testing correction in a very fast manner. [FastQTL](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4866519/pdf/btv722.pdf), now integrated in [QTLtools](https://qtltools.github.io/qtltools/), is one of the standard methods for eQTL mapping.



