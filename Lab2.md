# Lab 2: Partitioned analyses; bootstrapping

## Alignment Concatenation

It is common in phylogenetic analysis to have sequence data from
multiple genes. There are 2 approaches you can take in this case:

1. If the genes are unlinked (i.e., can be assumed to segregate
   independently), then you can use a __"species tree" method__ that
   statistically accounts for differences in the individual gene
   trees, typically using population-genetic models of stochastic
   coalescence. Species tree methods are an active area of research in
   systematic biology, particularly in the context of genome-scale
   data generated using next-generation sequencing technology.

2. If the genes are linked (e.g., all are from the chloroplast or
   mitochondrial genome), *or* if you are willing to assume that they
   share the same phylogenetic history, then you can do a
   __concatenated analysis__, as follows.

### 1. Assemble the data

For this exercise, we will continue our analysis of the maple genus,
*Acer*. We have alignments of 5 chloroplast regions, assembled using
the same workflow from the previous lab. Download the zip file and
extract the alignments to your working folder (here named
`phylogeny`).

* [Acer-alignments.zip](https://dl.dropboxusercontent.com/s/rd0r7fwlvjtubit/Acer-alignments.zip)
