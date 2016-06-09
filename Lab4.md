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

Download the script here:

* [__annotate-tree.py__](https://dl.dropboxusercontent.com/s/vmfjyxvm0sayo2i/annotate-tree.py)

and place it in the folder where you saved the results from the RAxML and MrBayes analyses.

## Get the tree files (if you didn't save them)

We will use the maximum-likelihood tree from RAxML:

* [__RAxML_bipartitions.Acer-combined.tre__](https://dl.dropboxusercontent.com/s/9pqjyrw5jm06rhc/RAxML_bipartitions.Acer-combined.tre)

and the majority-rule consensus tree from MrBayes, which contains posterior support values embedded as comments in the Nexus file:

* [__mrbayes.Acer-combined.con.tre__](https://dl.dropboxusercontent.com/s/nd7xooyodg6dffj/mrbayes.Acer-combined.con.tre)

## Understanding the script

1. Open the script in a text editor, e.g., `Notepad++`.

2. Open a command prompt and start `ipython`.

3. Navigate to the folder containing the script and the tree files. (Remember: you can type `TAB` to autocomplete the folder name.)

    ```bash
    cd phylogeny/
    ````

We will copy and paste the code interactively to understand how it works.

The Python idiom _from_ __module__ _import_ __*__ is used to import all the functions and variables from a module into the current namespace. __Ivy__ has a module called `interactive` that defines a number of useful functions for interactive work, such as displaying interactive tree windows.

```python
from ivy.interactive import *
```

We have 2 trees of interest: the maximum-likelihood RAxML tree in Newick format with bootstrap support values as internal node labels, and the MrBayes consensus tree with posterior support values embedded as comments in the Nexus file.

The function `ivy.tree.read(source, format='newick')` reads a single tree from `source` -- here a file name -- and creates a tree structure of linked `Node` objects. It returns the root node of the tree.

Read the RAxML tree and assign it the variable `rax`. This is the tree will will show in the figure.

```python
rax = ivy.tree.read('RAxML_bipartitions.Acer-combined.tre', format='newick')
```

We can make an interactive tree figure to view it:

```python
fig = treefig(rax, branchlabels=False, mark_named=False, highlight_support=False)
```

Rotate the branches for a cleaner view:

```python
fig.ladderize()
```

Read the MrBayes consensus tree (in Nexus format) having embedded posterior support values, and assign it to the variable `mb`.

```python
mb = ivy.tree.read('mrbayes.Acer-combined.con.tre', format='nexus')
```

We need to map the nodes in `mb` to the nodes in `rax`. Since both trees are rooted, and relate the same taxa, nodes can be identified by their set of descendant taxon labels ("leaf sets"). The `leafsets` method creates a mapping (dictionary) of internal nodes to their leaf sets.

```python
rax_leafsets = rax.leafsets(labels=True)
mb_leafsets = mb.leafsets(labels=True)
```

The dictionary returned by `leafsets` has nodes as keys and leaf sets as values. Since we want to look up the node that corresponds to a leaf set, we need to store leaf sets as keys and nodes as values.

```python
for d in rax_leafsets, mb_leafsets:
    for node, leaves in d.items():
        d[leaves] = node
```

For each clade (non-root internal node) in the `mb` tree, find the corresponding node in the `rax` tree and map it to its posterior support. Note: there is no guarantee that a matching node will be found. Here, a new dictionary is created to hold the mapping, called `rax_posteriors`.

```python
rax_posteriors = {}
for mbnode in mb.clades():
    leafset = mb_leafsets[mbnode]
    raxnode = rax_leafsets.get(leafset)
    if raxnode: # a match
        posterior = mbnode.meta['prob']
        rax_posteriors[raxnode] = posterior
```

Now we make a function `draw_support` to "decorate" the figure of the `rax` tree with bootstrap and posterior support labels. The function iterates over internal nodes in the tree, drawing the bootstrap value above and the posterior support below each branch. It uses the `rax_posteriors` dictionary from above.

```python
def draw_support(plot):
    text = ivy.vis.symbols.text
    for n in rax.clades():
        c = plot.n2c[n]
        bootstrap = n.label
        text(plot, c.x, c.y, bootstrap, xoff=-2, yoff=2,
             valign='bottom', halign='right')
        if n in rax_posteriors:
            posterior = '{:.2f}'.format(rax_posteriors[n])
            text(plot, c.x, c.y, posterior, xoff=-2, yoff=-2,
                 valign='top', halign='right')
```

Here, `fig` is a `TreeFigure` object (window) with 2 tree plots: the `overview` plot and the `detail` plot. We want to add support values to the `detail` plot. We do this by passing our `draw_support` function to the `decorate` method of the `detail` plot:

```python
fig.detail.decorate(draw_support, store='support')
```

We can now interactively inspect the tree figure and see that the bootstrap and posterior labels have been added:

![](https://dl.dropboxusercontent.com/s/j7vcu5pgpf9oj53/decorated.png)

Let's remove '_' from the taxon names, for better readability.

```python
for leaf in rax.leaves():
    leaf.label = leaf.label.replace('_', ' ')
```

The final step is to make a "hard copy", i.e., a non-interactive figure (PDF) that we might use in a publication.

```python
hardcopy = fig.hardcopy()
hardcopy.savefig('Acer-bootstrap-posteriors.pdf')
```
