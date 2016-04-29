# Overview

The course will provide an introduction to phylogenetic methods, emphasizing their application to ecological research. The main topics will cover:

* basic tree reconstruction from DNA sequence data
* sources of phylogenetic information
* comparative analysis of phenotypic traits
* metrics for studies of community assembly and conservation

The format will be 2-hour sessions: 30--45 minutes of lecture and discussion, and 75--90 minutes of hands-on computer exercises and tutorials.

# Introduction: why phylogenetics?

### Lecture/discussion ([slides](https://dl.dropboxusercontent.com/s/961ysfu9qbu7m7i/introduction.pdf))

* significance to biology
* basic concepts and terminology

    * relatedness
	* monophyly
	* homology

### Computer exercises:

* software installation:

	* [UGENE](Installing-UGENE)
	* [Python](Installing-Python)

# Working with DNA sequence data

Topics:

* sequence alignment
* getting sequence data from Genbank
* models of sequence evolution

Software:

* [UGENE](http://ugene.net/download.html)


# Tree inference: maximum likelihood

Topics:

* bootstrapping
* tree visualization

Software:

* RAxML

Viewing trees:

* [FigTree](http://tree.bio.ed.ac.uk/software/figtree/)
* [Tree Illustrator](http://rawgit.com/OpenTreeOfLife/tree-illustrator/master/stylist/stylist.html)
* [iTOL](http://itol.embl.de/)

# Bayesian inference

Lecture/discussion:

* maximum likelihood vs Bayesian inference
* priors for phylogenetic parameters

Computer exercise:

* MrBayes

# Bayesian inference: molecular clocks and clade age estimation

Lecture/discussion:

* molecular clocks: theory and practice
* relaxed molecular clock models
* using fossils as calibrations for clade age estimation

Computer exercise:

* BEAST

# The comparative method

Lecture/discussion:

* models of continuous trait evolution

    * Brownian motion
    * Ornstein-Uhlenbeck process
    * phylogenetic signal: Pagel's λ, Blomberg's K

* correlated evolution: independent contrasts

Computer exercise:

* independent contrasts and phylogenetic signal in R

# Phylogeny and community ecology

Lecture/discussion:

* metrics for phylogenetic relatedness within and between communities

Computer exercise:

* community relatedness in Dendropy
