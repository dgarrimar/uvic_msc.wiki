### Table of Contents
**[1. OS and software pre-requisites](#os-and-software-pre-requisites)**<br>
**[2. Background](#background)**<br>
&ensp; **[2.1. Basics of Bash Programming](#basics-of-bash-programming)**<br>
&ensp; **[2.2. Basics of Git and GitHub](#basics-of-git-and-github)**<br>
&ensp; **[2.3. Basics of Docker](#basics-of-docker)**<br>
&ensp; **[2.4. Linear regression](#linear-regression)**<br>
&ensp; **[2.5. Basic concepts in genomics](#basic-concepts-in-genomics)**<br>
**[3. eQTL mapping pipeline](#eqtl-mapping-pipeline)**<br>
**[4. Final exercise](#final-exercise)**<br>


## 1. OS and software pre-requisites <a name="os-and-software-pre-requisites"></a><br>
### 1.1. OS
Make sure your OS fulfills the following requisites:
- Linux (Ubuntu >=Trusty/14.04, __64-bit__)
- Mac (OS X El Capitán >=10.11)
- Windows 10 Pro (build >=16215, __64-bit__ ) 


### 1.2. Bash
#### Linux and Mac
The Bash shell is available on Linux and Mac OS.
#### Windows
You need to install the _Windows Subsystem for Linux (WSL)_ following these [steps](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Choose [Ubuntu](https://www.microsoft.com/store/p/ubuntu/9nblggh4msv6) from the Linux distributions available.
### 1.3. Docker
#### Linux and Mac
Read the at Docker website to install [Docker for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
or [Docker for Mac](https://docs.docker.com/docker-for-mac/install/).
#### Windows 
Although the Docker daemon cannot run directly on _WSL_, you can use the Docker CLI in _WSL_ to connect to a remote Docker daemon running through _Docker for Windows_.
First, install [Docker for Windows](https://docs.docker.com/docker-for-windows/install/) and then follow these [instructions](https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly) to install the Docker CLI in the _WSL_.



## 2. Background<a name="background"></a><br>
We need to revisit several basic (and some advanced) concepts on statistics, informatics and molecular biology before addressing the eQTL mapping problem. 
### 2.1. Basics of Bash programming<a name="basics-of-bash-programming"></a><br>
The Bash shell is the command language interpreter that we will use along the course. The aim of this section is not to provide a comprehensive description of the Bash programming language, but to get to know the most useful commands and be able to write simple scripts. You can find here the [slides](https://docs.google.com/presentation/d/1KfvbDuFrA7Q7Z4ywob3cZGL5U5F5HYqR64b_8xB2pWA/edit?usp=sharing) and the [hands-on](https://github.com/dgarrimar/teaching/wiki/Bash--hands-on).

### 2.2. Basics of Git and GitHub<a name="basics-of-git-and-github"></a><br>
Git is a version control system that enables tracking changes in computer files and coordinating work on those files among multiple collaborators. GitHub is a web-based hosting service for version control using Git. You will use Git and GitHub to access the course materials and to upload the exercises. Learn the basics about them on our [slides](https://docs.google.com/presentation/d/1wF5B7NM4yvODBSBoyQTl0KRItz0IUrOuJMB2gXW5Rnk/edit?usp=sharing) and [hands-on](https://github.com/dgarrimar/teaching/wiki/Git-hands-on).

### 2.3. Basics of Docker<a name="basics-of-docker"></a><br>
Docker is a software that performs operating-system-level virtualization _aka_ containerization. This is an advanced topic in informatics and we will only cover the most basic concepts and usage. You will need Docker to run most of the software employed in the expression QTL pipeline. You can find here our [slides](https://docs.google.com/presentation/d/17o2fkvdi072aYieGSe2gPsRwG9V2-brdkaYEI_bgboY/edit?usp=sharing) and [hands-on](https://github.com/dgarrimar/teaching/wiki/Docker--hands-on).

### 2.4. Linear regression<a name="linear-regression"></a><br>
From the statistical point of view, eQTL mapping is essentially a _linear regression_ (and _multiple testing_) problem. We will adress these topics in detail in our [slides](https://docs.google.com/presentation/d/1wKgexTJ3lRrEhyn2e0-hUfmAZ-ZTn6Ry-8g9WrQXxds/edit?usp=sharing). This is a relatively advanced lesson for which you will need to review some basic concepts in statistics (probability, random variables, sample, population, Normal and Student's _t_ distributions, mean, variance, covariance, correlation, conditional probability, variable independence, hypothesis testing, confidence intervals, type I and II errors, power) and basic linear algebra (linear combinations, matrix multiplication and inversion).

### 2.5. Basic concepts in genomics <a name="basic-concepts-in-genomics"></a><br>
We will review several topics, from the very basic concepts in molecular biology (gene, genome, splicing, genetic variants, linkage disequilibrium, etc.) to others more advanced (Next-Generation Sequencing, RNA-Seq, SNP calling, genome browsers, Genome-Wide Association Studies, gene expression quantification, etc.) in our [slides](https://docs.google.com/presentation/d/1UOmZGcXhqraHVjQbeBcezXhxZxqq_99Y7pz3deSNbIo/edit?usp=sharing).  


## 3. eQTL mapping pipeline<a name="eqtl-mapping-pipeline"></a><br>
Once we have reviewed all the concepts listed above, we are finally ready to address eQTL mapping. First, in our [slides]() we will go over the main topics in eQTL mapping (input data pre-processing, _cis_ and _trans_ mapping, functional analyses, co-localization with GWAS hits, fine-mapping, etc.). Then in our [hands-on](), we will build our own eQTL mapping pipeline, to identify and analyze _cis_ expression QTLs in the framework of the [GEUVADIS project]().

## 4. Final Exercise<a name="final-exercise"></a><br>

Now it is your turn! Follow the instructions to complete and deliver the final exercise [here]().


