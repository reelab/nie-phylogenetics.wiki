# Lab 2: Partitioned analyses; bootstrapping

---

__NOTE:__ for these exercises it is a good idea to show all file
extensions in Windows Explorer.

![](https://dl.dropboxusercontent.com/s/xuossdrdd4teo0k/folder-options.png)

---

__In this lab we will:__

* produce a concatenated alignment and run a partitioned analysis
using
[__RAxML__](http://sco.h-its.org/exelixis/web/software/raxml/index.html)

* estimate clade support using the nonparametric bootstrap.


## Alignment concatenation

It is common in phylogenetic analysis to have sequence data from
multiple genes. There are 2 approaches you can take in this case:

1. If the genes are unlinked (i.e., can be assumed to segregate
   independently), then you can use a __"species tree" method__ that
   statistically accounts for differences in the individual gene
   trees, typically using population-genetic models of stochastic
   coalescence. Species tree methods are an active area of research in
   systematic biology, particularly for genome-scale data generated
   using next-generation sequencing technology.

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

#### Python code for concatenation

The following script will deal with all the above considerations. It
will read in all of our alignments and produce files needed by RAxML:

1. a new concatenated alignment in Phylip format, `Acer-combined.phy`
2. a file containing the partitions (sites corresponding to genes), `Acer-combined.parts`

The advantage of using a script here is that it is easily modified for
re-use with new data sets, saving much work in the future.


```python
from Bio import AlignIO
from collections import OrderedDict

# global script variables
genes = ('matK', 'psbAtrnH', 'psbMtrnD', 'rbcL', 'trnDT')
alns = [ AlignIO.read('Acer-{}.aln.fasta'.format(g), 'fasta') for g in genes ]
outfile_base = 'Acer-combined'
phyfname = outfile_base + '.phy'
partfname = outfile_base + '.parts'
lengths = [ x.get_alignment_length() for x in alns ]
empty = [ '-'*N for N in lengths ]

# M is a dictionary to hold the concatenated sequences by taxon
M = OrderedDict()
for i, a in enumerate(alns):
    for s in a:
        # strip off GenBank accession number
        taxon = '_'.join(s.id.split('_')[:-1])
        if taxon not in M:
            M[taxon] = empty[:]
        M[taxon][i] = str(s.seq)
for k,v in M.items():
    M[k] = ''.join(v)

# max taxon name length + 1
w = max([ len(x) for x in M.keys() ])+1

# write concatenated alignment in Phylip format
ntaxa = len(M)
nchar = sum(lengths)
with open(phyfname, 'w') as f:
    f.write('{} {}\n'.format(ntaxa, nchar))
    for k, v in M.items():
        k = k.ljust(w)
        f.write('{} {}\n'.format(k, v))

# write partition info to a file
with open(partfname, 'w') as f:
    i = 1
    for g, nc in zip(genes, lengths):
        f.write('DNA, {} = {}-{}\n'.format(g, i, i+nc-1))
        i += nc
```

##### Run the script

I often prefer to use the IPython console.

* Open a command prompt
* Start IPython:

	```
	Microsoft Windows [Version 6.1.7601]
	Copyright (c) 2009 Microsoft Corporation.  All rights reserved.

	C:\Users\PC>ipython
	```

* Navigate to your `phylogeny` folder

	`In [1]: cd phylogeny/`

* Copy the code block above and use the ipython `%paste` command:

	`In [2]: %paste`

The files `Acer-combined.phy` and `Acer-combined.parts` should now be
in the same folder.

### 2. Run RAxML

[__RAxML__](http://sco.h-its.org/exelixis/web/software/raxml/index.html)
is one of the fastest programs for maximum-likelihood tree inference,
especially for very large data sets. We will use
[__raxmlGUI__](https://sites.google.com/site/raxmlgui/) to run it.

* Download __raxmlGUI__ and extract the folder `raxmlGUI1.5b1` to your
  user folder (e.g. `C:\Users\PC`).
* Open a command prompt
* Navigate to the raxmlGUI folder and run the program

	```
		C:\Users\PC>cd raxmlGUI1.5b1`
		C:\Users\PC\raxmlGUI1.5b1>python raxmlGUI.py
	```

* You should see the main window:

![](https://dl.dropboxusercontent.com/s/rq7pxiov2ccl2d2/raxmlgui-fresh.png)

* Click __Load alignment__ and select the Phylip file `Acer-combined.phy`

* The data set includes 2 outgroup species, _Dipteronia sinensis_ and
  _Dipteronia dyeriana_. Specify one (it doesn't matter which) to root
  the inferred tree.

	__Question:__ why is only one outgroup needed?

* Specify the alignment partitions.

	* Select _Analysis ➞ Set/Edit partitions_.
	* Click _Options_ and select _Import partition file_. Select the file
	  `Acer-combined.parts`.

* It will ask __Use per-partition branch lengths?__ Choose __No__ --
  the inferred tree will have branch lengths in units of expected
  substitutions per site, averaged across all genes.

* The window should now appear like so:

![](https://dl.dropboxusercontent.com/s/xjrqlz2agazpvuv/raxmlgui-main.png)

* The default analysis is to infer the maximum-likelihood tree and
  perform 100 bootstrap replicates.

* Click __Run RAxML__. A new console will open showing the running
  process:

![](https://dl.dropboxusercontent.com/s/oqtfwuawfwrru9k/raxmlgui-running.png)

* The analysis will proceed to infer 100 bootstrap replicate trees,
  and then find the maximum-likelihood tree. It will create several
  output files:

	* `RAxML_bestTree.Acer-combined.tre`: *maximum-likelihood (ML) tree
      in Newick format, with branch lengths*
	* `RAxML_bipartitions.Acer-combined.tre`: *ML tree with branch
      lengths, and bootstrap values as branch labels*
	* `RAxML_bipartitionsBranchLabels.Acer-combined.tre`: *ML tree with
      branch lengths, and bootstrap values as embedded comments*
	* `RAxML_info.Acer-combined.tre`: *information about the analysis*
	* `RAxML_bootstrap.Acer-combined.tre`: *all the trees inferred in
      the bootstrap replicates*

>If you don't want to wait for your computer to finish, you can
>download the results here: [raxmlgui-results.zip](https://dl.dropboxusercontent.com/s/1j7ttr1yx16wcxr/raxmlgui-results.zip)

### 3. See the results

There are many programs for viewing phylogenetic trees, and we will
try a selection of them in this course. Today, to view the results of
the analysis, we will use [__Ivy__](https://github.com/rhr/ivy), a
Python package that I wrote for use in my lab. Ivy can be used as a
library of functions for manipulating phylogenetic data, and also
interactively for tree visualization.

* Open a command prompt and run `ipython`

* Navigate to the folder containing the RAxML results

	```python
	In [1]: cd phylogeny/
	```

* Import the interactive functions of Ivy:

	```python
	In [2]: from ivy.interactive import *
	```

* Read the tree file `RAxML_bipartitions.Acer-combined.tre`, assigning
  the string to a variable name (e.g., `s`)

	```python
	In [3]: s = open('RAxML_bipartitions.Acer-combined.tre').read()
	```

* You can see that `s` is a string in Newick format:

	```python
	In [4]: print s
	```

* Create an interactive tree figure, assigning it to a variable,
  e.g. `f`:

	```python
	In [5]: f = treefig(s)
	```

* This will open a new window showing the tree. On the left is an
  overview of the entire tree; on the right is a detail view that can
  be zoomed, panned, etc.

![](https://dl.dropboxusercontent.com/s/vnbuqg7klppuv6v/ivy-treefig-1.png)

* This window is interactive. To see some documentation on controls,
  read the internal documentation -- use ipython's `?` command:

	```
	In [6]: f?
	```

* Briefly:

	* scrolling with the mouse will zoom in/out (hold `CTRL` and
      `SHIFT` to constrain zoom to vertical/horizontal axis)
	* pressing the `t` key will zoom out to the full extent

* By default, internal node labels (in this case, bootstrap values)
  are shown. To hide them, return to the console:

	```
	In [7]: f.toggle_branchlabels()
	```

	Note that the figure window updates immediately. __Ivy__ is unique
    among phylogeny viewers in allowing simultaneous interactive
    control of the visualization from the console and the graphical
    interface.

* Notice that some branches are drawn with darker/thicker lines. These
  indicate branches with bootstrap values greater than 70%, often
  considered a threshold for 'strong' support. As you can see, many
  branches are not strongly supported.

* Improve the layout of the visualization by rotating nodes to order
  branches by size:

	```
	In [8]: f.ladderize()
	```

* The figure should now look like this:

![](https://dl.dropboxusercontent.com/s/t5hxy84m0sulsk6/ivy-treefig-2.png)

* Where is _Acer triflorum_? We can locate it from the console:

	```python
	In [9]: f.highlight('triflorum')
	```

	This finds all nodes with labels containing `triflorum` and draws
    their branches in red. In this case, the branch for _Acer
    triflorum_ is very short, so it's hard to see. Let's highlight the
    branches connecting it with our outgroups, _Dipteronia_:

	```python
	In [10]: f.highlight(['triflorum','Dipteronia'])
	```

	The position of _Acer triflorum_ should now be clearer: it is in a
    clade with _Acer maximiwiczianum_, _Acer mandshuricum_, and _Acer
    griseum_.

![](https://dl.dropboxusercontent.com/s/z5bxeing8khr75t/ivy-treefig-3.png)


---
##### The Newick format: branch lengths and branch labels

The file `RAxML_bipartitions.Acer-combined.tre` contains the
maximum-likelihood tree in Newick format, with branch lengths and
bootstrap values. The figure below shows how this information is
stored in a Newick string.

![](https://dl.dropboxusercontent.com/s/tvl8dgbapqezvzc/newick-branch-labels-lengths.svg)

Above, "Joe" is used to illustrate that internal node labels can be
arbitrary text, unlike branch lengths, which must be numeric. RAxML
writes the bootstrap values of clades as internal node labels (in this
case, integers between 0 and 100).

---
