# Lab 3: Bayesian inference using MCMC

Today we will learn:

* basic MCMC analysis using MrBayes
* use of the CIPRES computing cluster
* summarizing the output of MrBayes using Tracer
* view the consensus tree in Figtree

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

[__FigTree__](http://tree.bio.ed.ac.uk/software/figtree) is a Java
program for viewing phylogenetic trees by the same author as Tracer.

* Download Figtree: [FigTree v1.4.2.zip](http://tree.bio.ed.ac.uk/download.html?name=figtree&id=90&num=2)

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

The first line is the obligatory declaration, followed by a
comment. Comments are meant to be read by humans, but ignored by
programs reading the file.

    #NEXUS
	[This is a comment - in Nexus files, comments are enclosed by square brackets.]


#### The DATA block

Next we begin the data block. Note that Nexus statements must end with
a semicolon, `;`.

	[The data block, containing the concatenated alignment from last time]
	BEGIN DATA;

Next are descriptors of the data matrix: the number of taxa (rows) and
characters (columns), the data type, etc.

    dimensions ntax=104 nchar=5358;
	format datatype=DNA gap=- missing=?;

Next, the matrix itself (note final semicolon):

    matrix
	Acer_wilsonii            ATGCCTCCTCTTTACATTTATTGCGATTCTTTCTTCATGAGTATTTTAACT...
	Acer_campbellii          -------------------------------TCTTCATGAGTATTTTAATT...
	Acer_pseudosieboldianum  ATGCCTCCTCTTTACATTTATTGCGATTCTTTCTTCATGAGTATTTTAACT...
	Acer_tenuifolium         --GCCTCCTCTTTACATTTATTGCGATTCTTTCTTCATGAGTATTTTAACT...
	Acer_japonicum           --GCCTCCTCTTTACATTTATTGCGATTCTTTCTTCATGAGTATTTTAACT...
	Acer_tutcheri            --------------------TTGCGATTCTTTCTTCATGAGTATTTTAACT...
	Acer_fabri               ATGCCTCCTCTTTACATTTATTGCGATTCTTTCTTCATGAGTATTTTAACT...
	...                      ...
	Acer_catalpifolium       ---------------------------------------------------...
	;

Next we close the block:

	END;

#### The MRBAYES block

Open the block:

	BEGIN MRBAYES;

Here, we put all the commands that configure the analysis. First,
define a character set (`charset`) for each gene. (This is very similar
to the partitions file we created for RAxML.)

	charset matK = 1-784;
	charset psbAtrnH = 785-1678;
	charset psbMtrnD = 1679-2365;
	charset rbcL = 2366-3835;
	charset trnDT = 3836-5358;

Next, we define a partition set, called `by_gene`, and instruct the
analysis to use it.

	partition by_gene = 5: matK, psbAtrnH, psbMtrnD, rbcL, trnDT;
	set partition = by_gene;

Next, we specify the model of evolution for the partitions. As done
previously, we will use the GTR model (6 rate parameters) with
gamma-distributed rate variation across sites. The `lset` command sets
parameters relating to the likelihood of the data.

	lset applyto=(1,2,3,4,5) nst=6 rates=gamma;

The `unlink` command gives each partition its own set of
parameters. Here we unlink the parameters for nucleotide base
frequencies (`statefreq`), substitution rate (`revmat`), and the shape
of the gamma distribution for rate variation across sites (`shape`).

	unlink statefreq=(all) revmat=(all) shape=(all);

The `prset` command is for setting prior probability distributions for
model parameters. We will leave most of these at their default values
(which you can see using the `Showmodel` command). Here, we specify
that the average rate of evolution can vary across partitions (by
default, values are drawn from a Dirichlet(1,...1) distribution).

	prset applyto=(all) ratepr=variable;

Specify the outgroup:

	outgroup Dipteronia_sinensis;

Finally, we specify the MCMC run conditions using the `mcmcp`
command. There are many options available; the default values can be
viewed with the command `help mcmc`. Here we focus on the number of
generations (length of the run; `ngen`); the number of parallel chains
(`nchains`)---the first is the "cold" chain and the rest are
incrementally "heated"; how often to sample the chain to estimate the
posterior distribution (`samplefreq`); how often to print progress to
the screen (`printfreq`); and the common base name for the output
files (`filename`).

	mcmcp ngen=1000000 nruns=2 nchains=4 samplefreq=1000 printfreq=1000;
	mcmcp filename=mrbayes.Acer-combined;

__Note:__ by default, MrBayes runs 2 independent analyses in parallel
(`nruns=2`), and monitors them for convergence. This is helpful to
check that the MCMC is sampling the true posterior, and is not stuck
in a local region of tree/parameter space.

Now that all options have been set, the `mcmc` command runs the
analysis:

	mcmc

After the analysis has completed, to summarize the posterior
distribution of trees, use the `sumt` command:

	sumt filename=mrbayes.Acer-combined nruns=2 relburnin=yes burninfrac=0.25;

Finally, don't forget to close the `MRBAYES` block:

	END;


## 2. Test the Nexus file

Now let's test the file to make sure it runs as expected. UGENE
includes a copy of MrBayes compiled for Windows, located here:

	C:\Program Files\Unipro UGENE\tools\mrbayes-3.2.3\mb.exe

Open a command prompt and navigate to your working directory
(e.g. `phylogeny`) where you have downloaded the [__Acer-combined.nex__](https://dl.dropboxusercontent.com/s/wcvfjgz2bqdrs7t/Acer-combined.nex) file.

Start MrBayes in interactive mode:

	C:\Program Files\Unipro UGENE\tools\mrbayes-3.2.3\mb.exe -i

Execute (run) the file:

	execute Acer-combined.nex

The analysis should start:

![](https://dl.dropboxusercontent.com/s/61bxbxtovwpg6r5/mrbayes-running.png)

The analysis is likely to take a long time on a typical laptop
computer, so type `CTRL-D` to terminate it.

## 3. Run the analysis on CIPRES

If you do not have access to a high-performance workstation or server,
it is still possible to do computationally intensive phylogenetic
analyses using [__CIPRES__](https://www.phylo.org), an online resource
funded by the US National Science Foundation. In this section we will
go through the process of submitting our `Acer-combined.nex` analysis
to CIPRES.

1. Go to the CIPRES login page: https://www.phylo.org/portal2

	* [Register](https://www.phylo.org/portal2/register.action) for an
      account, and log in. You should do this if you intend to do
      "real" analyses.

	* Alternatively, for this demonstration, you can just click
      [Proceed without Registering](https://www.phylo.org/portal2/guestLogin.action). (I
      will assume you chose this option.)

2. On the left side of the page, click __Guest Folder__.

3. Click __Data__, and then __Upload/Enter Data__.

4. Click the __Choose Files__ button and select the file `Acer-combined.nex`.

5. Click __Save__.

6. Next, create a *task* for the MrBayes run. On the left side of the
   page, click __Tasks__ and then __Create New Task__.

7. In the __Description__ field, enter a name of the task, e.g. `mrbayes-acer`.

8. Click __Select Input Data__ and select the `Acer-combined.nex`
   file. Click __Select Data__ to save.

9. Click __Select Tool__ and choose __MrBayes on XSEDE__.

10. Click the button __148 Parameters Set__ (or the __Set Parameters__
    tab).

11. We have already specified the analysis parameters in the Nexus
    file, so we only need to change 2 settings here:

	* check *My Data Contains a MrBayes Data Block*
	* set *Maximum Hours to Run* to `3`

	It should appear as follows:

![](https://dl.dropboxusercontent.com/s/91bzw17xljvrvyp/cipres-mrbayes-task-1.svg)

12. Click __Save and Run Task__. You should now see the task
	listed. Click __View Status__ to monitor the task as it runs.

13. When the run is finished (__Status__ `COMPLETED`) click the Output
    __View(2)__. From the __View Task Output__ page, choose __Select
    all__ files and click __Download Selected__.

Without waiting for the run to finish, download the results files
and place them in your `phylogeny` folder:

* [__mrbayes.Acer-combined.zip__](https://dl.dropboxusercontent.com/s/hkcxt2m700ywtqw/mrbayes.Acer-combined.zip)


## 4. Check the results using Tracer

To see summaries of the parameters estimated by MrBayes, *and* to
check that the MCMC run achieved __convergence__---meaning stable
sampling of the posterior distribution for all parameters---we will
use the program
[__Tracer__](http://tree.bio.ed.ac.uk/software/tracer). Download and
unzip the folder and double-click the `Tracer v1.6.exe` file inside
it.

* __Note:__ you must have [Java](http://java.com/ko/download)
  installed to run Tracer.

1. Open Tracer and choose *File > Import Trace File...*

2. Select the MrBayes output files containing the parameter
   samples. These are called __trace files__ because they trace the
   path of the MCMC run through parameter space. Since MrBayes ran 2
   independent analyses, there will be 2 trace files:

	* `mrbayes.Acer-combined.run1.p`
	* `mrbayes.Acer-combined.run2.p`

	__Note__: change the file selector to show all files. Select both
    files by pressing `CTRL` while clicking them.

	![](https://dl.dropboxusercontent.com/s/0mjwhqco09si9pd/tracer-select-multi.svg)

3. __Tracer__ shows the opened trace files, a list of the parameters
   sampled, and a pane where one or more parameters can be plotted in
   different ways.

	![](https://dl.dropboxusercontent.com/s/8k9l44rfzkokb14/tracer-main-window.svg)

4. __Effective sample size (ESS)__. Notice the __ESS__ column in the
   parameters (Traces) pane. This indicates how well the parameter was
   sampled, and is calculated (more or less) by dividing the length of
   the chain by the amount of autocorrelation between samples.

	__In phylognetics, the general rule of thumb is that ESS should be
    greater than 200 for all parameter estimates.__ Notice that for
    the second run, shown above, the log-likelihood ESS is 141. This
    means the run was perhaps too short. However, combining both runs
    increases the ESS value to 336.

## 5. View the tree in FigTree

In the previous section we used the `sumt` command in MrBayes to
produce a consensus tree with posterior support values for clades. The
tree is in the Nexus file `mrbayes.Acer-combined.con.tre`.

Open `mrbayes.Acer-combined.con.tre` in FigTree. The various controls
for how the tree is displayed and what information is shown are along
the top and left sides of the window.

To expand the tree vertically, adjust __Expansion__ in the __Layout__
panel.

To view the posterior support values for clades, expand and check the
__Branch labels__ side panel. For __Display:__ select `prob(percent)`
(or `prob` with 2 significant digits).

To find our species of interest, *Acer triflorum*, use the search bar
in the top right corner.

![](https://dl.dropboxusercontent.com/s/cgiavrpi8dnfxva/figtree-main.svg)
