# **FastS conformation generation**

- Users are **recommended** to provide a list of candidate structures in [FastS](mformat#FASTS) format for each transcript.
- Otherwise, RSQ will use [Sfold](http://sfold.wadsworth.org/License_info.html) program, the core of SeqFold, to sample a set of conformations based on pre-defined constraints. SeqFold was used in [Wan's Nature paper](http://www.nature.com/nature/journal/v505/n7485/full/nature12946.html).

# **User provided conformation set**

- Multiple structures can be provided in multiple lines in [FastS](mformat#FASTS) format.
- Scores are free energy by default, but are optional for the following analysis.
<pre>>NM_001089591-partial
UUGAGGUGCCGCUGUUGCUGCUCGUGUUAAAUCUAGAACCGUAGCCAGACAUGGGACUGGAGGACGAGCAAAAGAUGCUU
.......((.((....)).((((((.((................................)).)))))).......))..        (-9.83)
..........((..((((((..(......................................)..).))))).....))..        (-4.84)
....(((...((....)).((((((.((................................)).)))))).......))).        (-9.63)
..................................................................((((.....)))).        (-2.3)
..........((..(((((...(((.((................................)).)))))))).....))..        (-5.53)
..........((......(((((((.((................................)).)))))))......))..        (-10.63)</pre>

# **Collecting conformations from existing tools**

- RSQ has wrappers for various RNA structure prediction tools.

### Default structure predictor: Sfold

- Sfold is recommended since it can sample conformations from a weighted Boltzmann-ensemble, which well presents the conformation distribution.
- 1000 structures are sampled from a Boltzmann weighted ensemble. 
- Constraints are applied while sampling.
- Centroids are taken as candidate structures.

| Sfold: Visualization of Boltzmann-weighted ensemble |
|:---------------------------------------------------:|
|<img src="https://github.com/tsznxx/imgs/blob/master/rsq/F1.large.jpg" width="500">|
|Ding, Y., et al. (2005). "RNA secondary structure prediction by centroids in a Boltzmann weighted ensemble." RNA 11(8): 1157-1166.|

- Usage:
<pre><code>usage: rsq fold [-h] -i sce_genes.fc [-p 10] [-n 1000] [-w ./workdir] [-k]
                [-o out.fs]<br>
Program: rsq fold (Fold RNA structures given FastC constraints.)<br>
optional arguments:
  -h, --help            show this help message and exit<br>
Input options:
  -i sce_genes.fc, --infile sce_genes.fc
                        Constraints in FastC format.
  -p 10, --processors 10
                        Number of processors to run. [Default = 10].
  -n 1000, --nstructures 1000
                        Number of structures sampled by sfold. [Default =
                        1000].<br>
Output:
  -w ./workdir, --workdir ./workdir
                        Directory for sfold temporary files. [Default is
                        './workdir']
  -k, --keep            Keep the temporary files if specified.
  -o out.fs, --outfile out.fs
                        Sfold output file. Default is standard output.<br>
dependency rsq,ngslib</code></pre>

- Demo example: Given a FastC file: demo.fc 
<pre><code>> rsq FastS generate -i demo.fc -p 2 -o demo.fs</code></pre>

### Using multiple RNA structure prediction software.

- RSQ has wrappers for many other RNA structure prediction software including RNAFold, RNAStructure, mFold, UNAFOld, pknots, pknotsRG and ipknot.
- Currently supported tools are listed. More will become available.


| Structure prediction tools | Function to call |
|:---------------------------|:-----------------|
|[Sfold-2.2](http://sfold.wadsworth.org/License_info.html)|rsq.Predictor.sfold(fc,T=37.,threshold=0,**kwargs)|
|[ViennaRNA-1.8.4](http://www.tbi.univie.ac.at/RNA/>ViennaRNA-1.8.4)|rsq.Predictor.RNAfold(fc,T=37.,threshold=0,**kwargs)|
|[RNAStructure-5.6](http://rna.urmc.rochester.edu/RNAstructure.html)|rsq.Predictor.Fold(fc,T=37.,threshold=0,**kwargs)|
|[Mfold-3.6](http://mfold.rna.albany.edu/?q=mfold)|rsq.Predictor.mfold(fc,T=37.,threshold=0,**kwargs)|
|[UNAFold-3.8](http://mfold.rna.albany.edu)|rsq.Predictor.UNAFold(fc,T=37.,threshold=0,**kwargs)|
|[pknotsRG-1.3](http://bibiserv.techfak.uni-bielefeld.de/download/tools/pknotsrg.html)|rsq.Predictor.pknotsRG(fc,T=37.,threshold=0,**kwargs)|
|[pknots-1.08](http://selab.janelia.org/software/pknots/pknots.tar.gz)|rsq.Predictor.pknots(fc,T=37.,threshold=0,**kwargs)|

- Users are responsible to apply for permission, download and install these tools.
- To use these programs in RSQ package, users should put the executables into a $PATH included directory, such as $HOME/bin or $HOME/local/bin.

- For example, in order to call RNAStructure tool, install RNAStructructure software first. Then make sure the 'Fold' binary is callable anywhere.
<pre><code>&gt;Fold</code></pre>
Output:
<pre>Incorrect number of required parameters given.
USAGE: Fold <seq file> <ct file> [options]
Use any of the following options to get a help message: -h -H --help</pre>
Then call it in python with RSQ package:
<pre><code>&gt;&gt;&gt;rsq.Predictor.Fold(fc,37) # fc is the constrained sequence in FastC format.</code></pre>
Using multiple software to generate conformation set.
<pre><code>&gt;&gt;&gt;rsq.Predictor.FoldMerge(fc,37,0,['RNAStructure','sfold'])</code></pre>

## **Visualization of RNA secondary structures**

Draw figures for the predicted secondary structures
<pre><code>>rsq draw -i demo.fs -s demo</code></pre>

Predicted secondary structures:

<img src="https://github.com/tsznxx/imgs/blob/master/rsq/rsqs1.png" width="300" height="300">
<img src="https://github.com/tsznxx/imgs/blob/master/rsq/rsqs2.png" width="300" height="300">
