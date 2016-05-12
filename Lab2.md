# Lab 2: Partitioned analyses; bootstrapping

## Alignment concatenation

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
   __concatenated analysis__, sometimes called a __partitioned
   analysis__, in which the gene alignments are joined together
   (concatenated) and a separate set of DNA model parameters is
   estimated for each gene (data set partition).

### 1. Assemble the data

For this exercise, we will continue our analysis of the maple genus,
*Acer*. We have alignments of 5 chloroplast regions, assembled using
the same workflow from the previous lab.

* Download this zip file: [Acer-alignments.zip](https://dl.dropboxusercontent.com/s/rd0r7fwlvjtubit/Acer-alignments.zip)

* Extract the alignments to your working folder (here named `phylogeny`). The files are:

	* Acer-matK.aln.fasta
	* Acer-psbAtrnH.aln.fasta
	* Acer-psbMtrnD.aln.fasta
	* Acer-rbcL.aln.fasta
	* Acer-trnDT.aln.fasta

Open these files in UGENE or a text editor (Notepad++) and see that
the data are in FASTA format, and each sequence description consists
of the species name and the GenBank accession number,
e.g. `>Acer_wilsonii_HQ427337`.

We want to produce a concatenated alignment that joins the gene
sequences for each taxon, as in the diagram below.

![](https://dl.dropboxusercontent.com/s/kvo36zclmd6h9h5/concatenated-genes.svg)

There are 3 logistical considerations.

1. Some sequences may be missing for some taxa, so the new alignment
   must be filled with "missing data" symbols. For DNA this is
   typically `-`.

2. Sequence descriptions contain GenBank accession numbers, which must
   be removed.

3. We need to record the partitions -- the site positions in the new
   alignment that correspond to each gene -- to specify separate
   substitution models in the phylogenetic analysis.

#### Python code
