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

## 1. Prepare the data for MrBayes

*A brief review.*---Last time, we used RAxML, which requires data in
Phylip format. This is a simple text format: the first line contains
the number of taxa and characters, and the following lines contain the
taxon-by-character matrix (alignment). An example is depicted below:

![](https://dl.dropboxusercontent.com/s/ozh15jab3ehgnzy/phylip-format.svg)

We also specified the *partitions* of our concatenated alignment in a
separate file, `Acer-combined.parts`:

	DNA, matK = 1-784
	DNA, psbAtrnH = 785-1678
	DNA, psbMtrnD = 1679-2365
	DNA, rbcL = 2366-3835
	DNA, trnDT = 3836-5358

All other directives for the RAxML analysis---the substitution model,
number of bootstrap replicates, and so on---were specified using
raxmlGUI, which in turn generates and runs the console command.

For example, here is the command from last time:

	raxmlHPC-PTHREADS-SSE3_8121.exe -T 2 -f a -x 791 -m GTRGAMMA -p 579 -N 100 -o Dipteronia_sinensis -s C:\Users\PC\Dropbox\NIE-phylogenetics\Acer-combined.phy -n Acer-combined.tre -q C:\Users\PC\raxmlGUI1.5b1\raxmlgui\part.txt -O -w C:\Users\PC\Dropbox\NIE-phylogenetics\

#### The Nexus format

Today we will analyze the same data using MCMC in MrBayes. A different
file format is required: the
[__Nexus__](https://en.wikipedia.org/wiki/Nexus_file) format. This
format was designed to contain not only the data for phylogenetic
analysis, but also directives and configuration commands. So it is
somewhat more complex.

The first line of a Nexus file must contain this declaration:

    #NEXUS

(Declarations are not case-sensitive.) Next, the file should contain
one or more *blocks*, which are declared with `BEGIN` and `END`:

    BEGIN BLOCKNAME;

	[content here ...];

	END;

where the value of `BLOCKNAME` indicates the kind of content in the
block: e.g., data or program-specific commands.

### Converting from Phylip to Nexus

To run our analysis in MrBayes, we need a Nexus file with 2 blocks:
`DATA` (for the concatenated alignment) and `MRBAYES` (for partitions,
MCMC configuration, etc.).

__Note:__ MrBayes is highly configurable: basically, every aspect of
the analysis can be specified. So, there are many possible commands,
all of which are documented in the
[manual](http://mrbayes.sourceforge.net/manual.php). Here, we will
focus on a small set of commands that are most relevant to our
analysis.

I have prepared a complete Nexus file for the analysis, available here:

* [__Acer-combined.nex__](https://dl.dropboxusercontent.com/s/wcvfjgz2bqdrs7t/Acer-combined.nex)

Let's go through each part of the file, to understand its construction.

The first line is the obligatory declaration:

    #NEXUS
	[This is a comment - in Nexus files, comments are enclosed by square brackets.]
