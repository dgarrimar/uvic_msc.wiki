### Table of Contents
**[1. OS and software prerequisites](#os-and-software-prerequisites)**<br>
**[2. Basics of Git and Github](#basics-of-git-and-github)**<br>
**[3. Docker](#basics-of-docker)**<br>
**[4. eQTL mapping](#eqtl-mapping)**<br>


## 1. OS and software pre-requisites <a name="os-and-software-prerequisites"></a><br>
### 1.1. OS
Make sure your OS fulfills the following requisites:
- Linux (Ubuntu >=Trusty/14.04, __64-bit__)
- Mac (OS X El Capitán >=10.11)
- Windows 7/8/10

### 1.2. Bash/Docker
#### Linux and Mac
The Bash shell is available on Linux and Mac OS. Read the documentation at Docker website to install [Docker for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/) or [Docker for Mac](https://docs.docker.com/docker-for-mac/install/).
#### Windows
Use [VirtualBox](https://www.virtualbox.org/) or [VMWare player](https://www.vmware.com/es/products/workstation-player.html) to import this [virtual machine](https://public-docs.crg.es/rguigo/Data/dgarrido/ubuntu18withDocker.zip) with `Ubuntu 18.04` and Docker pre-installed. Follow the instructions provided [here](https://public-docs.crg.es/rguigo/Data/dgarrido/instructionsUbuntuVMwithDocker.pdf).


## 2. Basics of Git and GitHub<a name="basics-of-git-and-github"></a><br>
Git is a version control system that enables tracking changes in computer files and coordinating the work on these files among multiple collaborators. GitHub is a web-based hosting service for version control using Git. Learn the basics about them on our [slides](https://docs.google.com/presentation/d/1NSdcUfEMoIstWBQibAjilGwoFR3n82w6DtPn-6iJUYk/edit?usp=sharing) and [hands-on](https://github.com/dgarrimar/uvic_msc/wiki/2.-Git-hands-on).

## 3. Basics of Docker<a name="basics-of-docker"></a><br>
Docker is a software that performs operating-system-level virtualization _aka_ containerization. This is an advanced topic and we will only cover the most basic concepts and usage. You can find here our [slides](https://docs.google.com/presentation/d/1w9Qsndskr1ll0YxaWqTcK8a5Qm27CYT_jANipIbgQcg/edit?usp=sharing) and [hands-on](https://github.com/dgarrimar/uvic_msc/wiki/3.-Docker-hands-on).

## 4. eQTL mapping<a name="eqtl-mapping"></a><br>
Expression quantitative trait loci (eQTLs) are genomic loci associated to the expression of one or more genes. Identifying them allows a better understanding of the mechanisms underlying GWAS associations and gene expression regulation, helping to bridge the gap between genotypes and phenotypes. In our [slides]() we will go over the main topics in eQTL mapping (input data pre-processing, cis and trans mapping, functional analyses, co-localization with GWAS hits, fine-mapping, etc.). Then in our [hands-on](https://github.com/dgarrimar/uvic_msc/wiki/4.-eQTL-mapping), we will build our own eQTL mapping pipeline, to identify and analyze cis expression QTLs in the framework of the GEUVADIS project.


