# Lab 4: annotating trees with Ivy

Today we will learn how to annotate a tree figure with information from different tree files - specifically, to show both __bootstrap__ and __posterior support__ values on the same tree.

As an example, we will use the maximum-likelihood tree from our previous RAxML analysis of the _Acer_ data set. We will show this tree with the RAxML bootstrap values and the posterior support values from MrBayes drawn on the branches.

To accomplish this, we will use my Python package
[Ivy](https://rhr.github.io/ivy).

## Install Ivy

1. If you have not done so already, install Python: see the [Software page](Software-we-will-use).

2. Re-install Ivy (to get the latest version). Open a command prompt and run the following command:

```bash
pip install https://github.com/rhr/ivy/archive/master.zip
```

## Get the script

* Download the script here:

    [__annotate-tree.py__](https://dl.dropboxusercontent.com/s/vmfjyxvm0sayo2i/annotate-tree.py)

	and place it in the folder where you saved the results from the RAxML and MrBayes analyses.

## Get the tree files (if you didn't save them)

* We will use the maximum-likelihood tree from RAxML:

    [RAxML_bipartitions.Acer-combined.tre](https://dl.dropboxusercontent.com/s/9pqjyrw5jm06rhc/RAxML_bipartitions.Acer-combined.tre)

    and the majority-rule consensus tree from MrBayes, which contains posterior support values embedded as comments in the Nexus file:

    [mrbayes.Acer-combined.con.tre](https://dl.dropboxusercontent.com/s/nd7xooyodg6dffj/mrbayes.Acer-combined.con.tre)

## Understanding the script

1. Open the script in a text editor, e.g., `Notepad++`.

2. Open a command prompt and start `ipython`.

3. Navigate to the folder containing the script and the tree files. (Remember: you can type `TAB` to autocomplete the folder name.)

    ```bash
    cd phylogeny/
    ````

We will copy and paste the code interactively to understand how it works.

```python
from ivy.interactive import *
```
