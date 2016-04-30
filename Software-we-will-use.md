## UGENE

[UGENE](http://ugene.net/) is a free bioinformatics system that provides a graphical user interface (GUI) for the analysis of molecular data.

> __NOTE:__ The download size is large, about 175 Mb. Once installed it uses about 1 Gb of disk space.

Here is a local copy of the Windows installer (faster download):

https://dl.dropboxusercontent.com/s/pg92nzoxnjbcp7h/ugene-1.22.0-win-x86-64-full.exe

## Python

[Python](https://www.python.org) is an easy-to-learn programming language with wide use, including scientific data analysis.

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
