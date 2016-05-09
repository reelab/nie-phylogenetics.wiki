# Lab 1: Introduction to DNA sequences and GenBank

![](http://bigtreestrategies.com/wp-content/uploads/2011/07/BigTree.jpg)

## Preface

__To prepare for this lab, please install UGENE and Python, following [these instructions](Software-we-will-use).__

## Introduction

DNA sequences are the raw data most commonly used reconstruct phylogeny. Here we will learn how to search for and download public data in GenBank. Specifically, we will learn how to:

- Search the NCBI databases by taxon
- Perform BLAST searches
- Download sequences

## Obtaining sequence data from GenBank

[**GenBank**](http://www.ncbi.nlm.nih.gov/Genbank/index.html) is a public database for genetic sequence data. It is part of the USA [National Center for Biotechnology information (NCBI)](http://www.ncbi.nlm.nih.gov/), which provides several linked databases for proteins, literature, taxonomy, etc.

### 1. Searching by taxon

We will look for nucleotide sequences of [_Acer triflorum_](https://en.wikipedia.org/wiki/Acer_triflorum), a beautiful tree native to northeastern China and Korea (and planted just outside).

* Go to the GenBank nucleotide database page: http://www.ncbi.nlm.nih.gov/nuccore
* Enter `Acer triflorum[Organism]` in the search field and click __Search__.

You will see a list of sequence records:

![](https://dl.dropboxusercontent.com/s/g8wujmv3pj0b6uq/genbank-1.png)

Click the first link [Acer triflorum chloroplast tRNA-Leu gene (partial) for transfer RNA-Leu and trnL-trnF intergenic spacer, isolate acc. 3](http://www.ncbi.nlm.nih.gov/nuccore/AJ413059.1) to bring up the full sequence record, including its source publication:

> Pfosser et al. 2002. [The origin of species of _Acer_ (Sapindaceae) endemic to Ullung Island, Korea.](http://www.jstor.org.proxy.uchicago.edu/stable/3093876) Systematic Botany 27:351-367. [PDF](https://dl.dropboxusercontent.com/s/ht1nu2xpyyude76/Pfosser-et-al-2002-SystBot.pdf)

The sequence is of an intergenic spacer from the chloroplast genome that is commonly used in plant phylogenetics. We will use it as starting point to discover how _Acer triflorum_ is related to other species of _Acer_.

### 2. Find related sequences using BLAST

[BLAST (Basic Local Alignment Search Tool)](http://blast.ncbi.nlm.nih.gov) is the standard method for finding similar (closely related) sequences from one or more candidate (query) sequences.

![](https://dl.dropboxusercontent.com/s/ay16142mwt5qj9u/genbank-2.png)

From the [sequence record page](http://www.ncbi.nlm.nih.gov/nuccore/AJ413059.1), click __Run BLAST__ to search GenBank for sequences similar to this one.

![](https://dl.dropboxusercontent.com/s/6mz130xq4u5b55l/blast.png)

BLAST queries take many options. For now, the only one to note is __Program Selection__. For phylogenetic relationships across species and higher taxa, we want to find sequences that have informative variation. So we want to use the __`blastn`__ program, which is designed to find relatively dissimlar sequences. (By contrast, __`megablast`__ is designed to find nearly identical sequences to the query.)

Click __BLAST__ to run the search.

---

#### Note on GenBank Accession Numbers

Notice that here, the BLAST query is not the DNA sequence itself, but only its __accession number__: `AJ413059.1`.

The GenBank [__accession number__](http://www.ncbi.nlm.nih.gov/Sequin/acc.html) is the primary unique identifier for sequence records. It is usually given without the trailing decimal part (which indicates the version, and is incremented if the record is updated in the GenBank database). You can specify a range of consecutive accession numbers between 2 endpoints like this: `U70192:U70194`. This can be useful for quickly downloading a set of sequences from a particular study.

---

### 3. Download the sequences

When the BLAST results page has loaded, scroll to the __Descriptions__ section and click __Select all__.

![](https://dl.dropboxusercontent.com/s/nsq4eyr0lyfyagh/blast-select-all.png)

Click __Download__, choose __FASTA (complete sequence)__ (the default), and click __Continue__. This will save the sequences to a file named __`seqdump.txt`__ in your Downloads folder.


---

#### Note on the FASTA sequence format

[__FASTA__](https://en.wikipedia.org/wiki/FASTA_format) is a simple and widely used text format for genetic sequence data. Sequences are represented by a *description line*, denoted by a leading `>`, followed by the sequence itself. For example, our query sequence in FASTA format is:

```
>gi|21388127|emb|AJ413059.1| Acer triflorum chloroplast tRNA-Leu gene (partial) for transfer RNA-Leu and trnL-trnF intergenic spacer, isolate acc. 3
ACCCGGGAATCAAAAATGGGCAATCCTGAGCCAAATCCTGTTTTACGAGAATAAAACAAAGCAAACAAGGGTTCAGAAAG
CGAGAAAAGGGATAGGTGCAGAGACTCAACGGAAGCTGTTCTAACAAATGGAGTTGACTGCCTTTTTTTGGGAAAGAAAG
GAAAATTAATCGAATATCAAAACTGCATAAAGGATAAAGGATAAGTCTATAATACACTATGGATACAAAATGAAAAATTA
GGATACAAAATGAAAAATTATCTCAAAAATGACAACCTGAAGCTGTATTTATATTAATGAAAAAGAAAACAAAAGAATTG
GGATTCCAAGTTGAAGAATCGAATATTCATTGATCAAATCATTCACTCCATAGTCTGGTAGATCGTTTCTTTTGAAGAAC
TGATTACTCAGACGAGAATAAAGATAGAGTCCCATTCTACATGTCAATATAAATACCGGCAACAATGAAATTTATAGTAA
GAGGAAAATCCGTCGACTTTAGAAATCGTGAGGGTTCAAGTCCCTCTATCCCCCCAAAAAGACCGATTTGACTATTTCTC
CTACCCTCTCTTTTTTTTAGTGGTTCAAAATTCGTTCTCTTTCTCATTCATTCTACCTTTTTACAAACGTATCAGAGCAG
AATTTTTTTTTTCTTTTATCACAATCACAAGTGGTGTGGTATATATGATATACGTACAAATGAACATCTTTGAACAAAGA
ATCCCGATTCACAATTCATATCATTGCTCATACTGAAACTTATAAATTATTCTATTCAAGAAATCGAATTCCACGCTCAA
GACTTTTAATACTTTTTTATCTTTTTTAATTGACATAGACCCCAGTCATCTAGTAAAATGAGGATGATGCGCCGGTAATG
GTCGGGATAGCTCAGCTGGTAGAGCAGAGGACTGAAAATCCTCGTGTC
```

---

__Open the file `seqdump.txt` in Notepad++__ (or other text editor) to see the BLAST results in FASTA format.

__Next, open the file with UGENE__, choosing __Join sequences into alignment__. The sequences are not yet aligned, but it is useful to just look at the data at this point.

![](https://dl.dropboxusercontent.com/s/8k1m0508w1xevxj/ugene-load-seqdump.png)

__Spend a few minutes learning how to navigate the window__: scrolling up and down, left and right, and most importantly, zooming in and out.

Zoom out the fullest extent. Do you notice anything strange about the data? One sequence, for _Acer buergerianum_, is much longer than the rest.

![](https://dl.dropboxusercontent.com/s/k25lk9scne25xj3/ugene-view-seqdump.png)

This is because the BLAST search returned the entire chloroplast genome for that species. For the time being, we will remove this sequence from our analysis. __Select the sequence and delete it__ (`DEL`).

Next, __save the file__:

![](https://dl.dropboxusercontent.com/s/ghwv442prxqva8o/ugene-save-alignment.png)

__"Clean up" the data.__ The Genbank description line for our FASTA sequences is too verbose for most phylogeny reconstruction programs. We will use Python to clean up the file, keeping only the species name and accession number in the description line.

Use your text editor to create a file in your working directory named `clean_fasta.py`. In it, copy and paste this code:

```python
from Bio import SeqIO

cleaned = []
for seq in SeqIO.parse('seqdump.txt', format='fasta'):
    accession = seq.id.split('|')[-2].split('.')[0]
    genus, species = seq.description.split('| ')[1].split()[:2]
    seq.id = '_'.join([genus, species, accession])
	seq.id = seq.id.replace("'",'')
    seq.description = ''
    seq.seq = seq.seq.ungap('-') # remove gaps
    cleaned.append(seq)

# save our cleaned data to a new file
SeqIO.write(cleaned, 'Acer-trnLF.fasta', format='fasta')
```

Open a command prompt, navigate to your working folder, and run the script:

	python clean_fasta.py

__Alternatively__, use the interactive Python console, `ipython`. Open a command prompt and type

	ipython

The `ipython` shell understands many standard UNIX commands, like `ls`, `pwd`, `cd`, and `mkdir`.

__Navigate to your working directory__ (containing `seqdump.txt`). Copy the Python code above and paste it into `ipython` using the command `%paste`.

![](https://dl.dropboxusercontent.com/s/jipw2pwip8xuv7g/ipython-clean-seqs.png)

This will create a new FASTA file of sequences with simplified headers, `Acer-trnLF.fasta`.

### 4. Align the sequences

Open `Acer-trnLF.fasta` in UGENE, again choosing __Join sequences into alignment__. Select _Actions ➞ Align ➞ Align with MUSCLE..._. Optionally, uncheck _Do not re-arrange sequences_:

![](https://dl.dropboxusercontent.com/s/8ks5jeza2b20tbx/ugene-muscle-dialog.png)

Click __Align__. Now if you zoom out, you should see all the sequences aligned:

![](https://dl.dropboxusercontent.com/s/j24sntco1xgb5v7/ugene-aligned-seqs.png)

Next __save the alignment__, choosing FASTA format, with a different file name, e.g. `Acer-trnLF.aln.fasta`.

![](https://dl.dropboxusercontent.com/s/ipnkcuauj80y42u/ugene-save-alignment-as.png)

### 5. Infer a maximum-likelihood tree with PhyML

Select _Actions ➞ Tree ➞ Build Tree_. For _Tree building method_ choose __PhyML__. For _Substitution model_ choose __GTR__. For _Display Options_ choose __Display tree in new window__.

![](https://dl.dropboxusercontent.com/s/gkka5ij1zw733g4/ugene-phyml-dialog.png)

Click __Build__ to run PhyML and build the tree. Depending on your computer, this may take several minutes. Once the tree appears, spend a few minutes exploring, learning how to use the tree viewer.

### 6. (Optional) Add outgroup sequences and re-build the alignment and tree.

I conducted another BLAST search with the same query sequence, but _excluding the genus Acer_, to find related sequences. The results from the genus _Dipteronia_ are here: [Dipteronia-trnLF.fasta](https://dl.dropboxusercontent.com/s/skzaortrnnmzqgj/Dipteronia-trnLF.fasta)

Can you figure how how to use UGENE to add these sequences to the current alignment and re-build the tree?
