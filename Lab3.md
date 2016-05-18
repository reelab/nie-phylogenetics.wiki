# Lab 3: Bayesian inference using MCMC

Today we will learn:

* basic MCMC analysis using MrBayes
* use of the CIPRES computing cluster
* summarizing the output of MrBayes using Tracer

[__MrBayes__](http://mrbayes.sourceforge.net) was the first widely
used program for Bayesian phylogenetic inference, and continues to be
popular for "typical" analyses of genetic sequence and/or
morphological data.

[__CIPRES__](https://www.phylo.org) is a public online resource for
phylogenetic analysis. It offers web-based access to all the most
popular programs, and runs them on a supercomputer facility
([XSEDE](https://www.xsede.org)) funded by the US National Science
Foundation.

[__Tracer__](http://tree.bio.ed.ac.uk/software/tracer) is a Java
program for analyzing the results of Bayesian phylogenetic analyses.

* Download Tracer: [Tracer v1.6.zip](http://tree.bio.ed.ac.uk/download.html?name=tracer&id=88&num=2)

## 1. Prepare the data for MrBayes: the NEXUS file format

### *A brief review*

Last time, we used RAxML, which requires data in Phylip format. This
is a simple text format, depicted below:

![](https://dl.dropboxusercontent.com/s/ozh15jab3ehgnzy/phylip-format.svg)

