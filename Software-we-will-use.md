## UGENE

[UGENE](http://ugene.net/) is a free bioinformatics system that provides a graphical user interface (GUI) for the analysis of molecular data.

> __NOTE:__ The download size is large, about 175 Mb. Once installed it uses about 1 Gb of disk space.

Here is a local copy of the Windows installer (faster download):

https://dl.dropboxusercontent.com/s/pg92nzoxnjbcp7h/ugene-1.22.0-win-x86-64-full.exe


---

## Python

[Python](https://www.python.org) is an easy-to-learn, general programming language with wide use in scientific data analysis.

We will use [Miniconda](http://conda.pydata.org/miniconda.html), a free Python distribution that provides many scientific libraries.

### 1. Download and run the installer

For Windows:

https://repo.continuum.io/miniconda/Miniconda-latest-Windows-x86.exe

Run the EXE file and accept the license and default installation options. For more information, see the [Miniconda web site.](http://conda.pydata.org/docs/install/quick.html#windows-miniconda-install)

### 2. Install scientific Python packages

Open a command prompt. For example, click *Start - Command Prompt* or type `command` into Cortana, and select the first option. Run the command

    conda install matplotlib scipy biopython lxml ipython jupyter pil

This may take several minutes.

### 3. Install phylogenetics packages

[Dendropy](http://www.dendropy.org/) is a library for manipulating phylogenetic trees and data. To install, run:

	pip install dendropy


[Ivy](https://github.com/rhr/ivy) is a library I wrote myself for interactively visualizing trees. To install, run:

	pip install https://github.com/rhr/ivy/archive/master.zip


---

## BEAST

[BEAST](http://beast.bio.ed.ac.uk/) is a program for Bayesian phylogenetic analysis, especially of molecular clocks and clade age (divergence time) estimation. It is written in Java.

### Install Java (if needed)

http://java.com/en/download/ or 한글: http://java.com/ko/download/

and follow instructions.

### Download BEAST

For Windows: https://github.com/CompEvol/beast2/releases/download/v2.4.1/BEAST.v2.4.1.Windows.zip

Extract the BEAST folder and place it in your working directory for this course (e.g., `C:/Users/PC/phylogenetics`).


---

## R

[R](https://www.r-project.org) is a widely used programming language for statistical analysis.

### Download and install R (basic files)

https://cran.r-project.org/bin/windows/base/

### Download and install R Studio

R Studio is an integrated computing environment for R code.

https://www.rstudio.com/products/rstudio/download/
