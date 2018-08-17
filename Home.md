### Table of Contents
**[1. OS and software pre-requisites](#os-and-software-pre-requisites)**<br>
**[2. Background](#background)**<br>
**[3. eQTL mapping pipeline](#eqtl-mapping-pipeline)**<br>
**[Contact](#contact)**<br>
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
### 2.1. Basics of Bash programming
The Bash shell is the command language interpreter that we will use along the course. The aim of this section is not to provide a comprehensive description of the Bash programming language, but to get to know the most useful commands and be able to write simple scripts. You can find here the [slides](https://docs.google.com/presentation/d/1KfvbDuFrA7Q7Z4ywob3cZGL5U5F5HYqR64b_8xB2pWA/edit?usp=sharing) and the [hands-on](https://github.com/dgarrimar/teaching/wiki/Bash--hands-on).

### 2.2. Basics of Git and GitHub 
Git is a version control system that enables tracking changes in computer files and coordinating work on those files among multiple collaborators. GitHub is a web-based hosting service for version control using Git. You will use Git and GitHub to access the course materials and to upload the exercises. Learn the basics about them on our [slides](https://github.com/dgarrimar/teaching/slides/git_and_github.pdf) and [hands-on](https://github.com/dgarrimar/teaching/wiki/Git-hands-on).

### 2.3. Basics of Docker
Docker is a software that performs operating-system-level virtualization _aka_ containerization. This is an advanced topic in informatics and we will only cover the most basic concepts and usage. You will need Docker to run most of the software employed in the expression QTL pipeline. You can find here our [slides](https://github.com/dgarrimar/teaching/slides/docker.pdf) and [hands-on](https://github.com/dgarrimar/teaching/wiki/Docker--hands-on).

### 2.4. Linear regression
From the statistical point of view, eQTL mapping is essentially a _linear regression_ (and _multiple testing_) problem. We will revisit these concepts in our [slides]().

### 2.5. Basic concepts in genomics I (genomes, genes, annotations, SNPs, LD)

### 2.6. Basic concepts in genomics II (NGS, RNA-Seq, GWAS)


## 3. eQTL mapping pipeline<a name="eqtl-mapping-pipeline"></a><br>
### 3.1. Concepts of eQTL mapping, co-localization and fine-mapping
### 3.2. Hands-on
### 3.3. Exercises


## Contact<a name="contact"></a><br>
Diego Garrido Martín  
diego.garrido@crg.eu   
<sub>Computational Biology of RNA Processing  
Centre for Genomic Regulation (CRG)  
Doctor Aiguader, 88  - 08003 BARCELONA<sub>


