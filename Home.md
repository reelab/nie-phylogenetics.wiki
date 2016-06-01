## Overview

The course will provide an introduction to phylogenetic methods, emphasizing their application to ecological research. The main topics will cover:

* basic tree reconstruction from DNA sequence data
* sources of phylogenetic information
* comparative analysis of phenotypic traits
* metrics for studies of community assembly and conservation

The format will be 2-hour sessions: 30--45 minutes of lecture and discussion, and 75--90 minutes of hands-on computer exercises and tutorials.

## 1. Introduction: why phylogenetics?

### Lecture/discussion ([slides](https://dl.dropboxusercontent.com/s/961ysfu9qbu7m7i/introduction.pdf))

* significance to biology
* evidence for common ancestry
* basic concepts and terminology

    * relatedness
	* monophyly
	* homology

### Computer exercises

* software installation: UGENE and Python ([see instructions](Software-we-will-use))

* [__Lab 1: introduction to DNA sequences and GenBank__](Lab1)


## 2. Tree inference: basic concepts ([slides](https://dl.dropboxusercontent.com/s/ur9xvav47k9t3r4/lecture2.pdf))

### Lecture/discussion

* sequence alignment
* optimality criteria
* models of sequence evolution
* search strategies

### Computer exercises ([Lab 1](Lab1))

* sequence alignment
* maximum-likelihood tree inference

## 3. Tree inference: clade support; introduction to Bayesian MCMC ([slides](https://dl.dropboxusercontent.com/s/nu3xa1q3trm7q2f/lecture3.pdf))

### Lecture/discussion

* bootstrapping
* introduction to Bayesian inference using Markov Chain Monte Carlo (MCMC)

### Computer exercises ([Lab 2](Lab2))

* maximum-likelihood inference of partitioned (multi-gene) data
* bootstrapping

## 4. Bayesian inference

### Lecture/discussion

_No lecture_

### Computer exercises

* [Lab3: MrBayes, CIPRES, Tracer, FigTree](Lab3)

## 5. Bayesian inference: molecular clocks and clade age estimation

### Lecture/discussion [slides](https://dl.dropboxusercontent.com/s/7rvdbfaftistgkz/lecture4.pdf)

* molecular clocks: theory and practice
* relaxed molecular clock models
* using fossils as calibrations for clade age estimation

### Computer exercises

* BEAST2: we will follow this tutorial:

    [DivergenceDatingTutorialv2.0.3.pdf](https://github.com/CompEvol/beast2/blob/master/doc/tutorials/DivergenceDating/DivergenceDatingTutorialv2.0.3.pdf?raw=true)

## 6. The comparative method

### Lecture/discussion

* models of continuous trait evolution

    * Brownian motion
    * Ornstein-Uhlenbeck process
    * phylogenetic signal: Pagel's λ, Blomberg's K

* correlated evolution: independent contrasts

### Computer exercises

* independent contrasts and phylogenetic signal in R

## 7. Phylogeny and community ecology

### Lecture/discussion

* metrics for phylogenetic relatedness within and between communities

### Computer exercises

* community relatedness in Dendropy
