# BinSanity v0.3 #
BinSanity contains a suite a scripts designed to cluster contigs generated from metagenomic assembly into putative genomes. What makes BinSanity unique is the usage of Affinity Propagation (AP) and its  biphasic approach. The biphasic approach whereby contigs are clustered initially with contig coverage followed by refinement using GC% and k-mer frequencies yields more complete bins than similar methods [(See the BinSanity Publication)](https://doi.org/10.7717/peerj.3035)

Additionally, AP is a deterministic algorithim that does not need to set the number of clusters. Affinity Propagation has been shown to be more effective than methods such as k-means in clustering of pictures using a facial recognition as well as identifying regulated transcripts [(Check out the paper here)](10.1126/science.1136800). 

Summary of to Binsanity v0.3
1. All Binsanity scripts have now been fully transitioned to python3 (tested on Python 3.6.8)
2. Deprecates input of '--ids' for Binsanity-profile 
3. Addresses bug where coverage files produced via Binsanity-profile would occasionally fail to read correctly.
4. Adds seperate thread flags for the Kmeans clustering and checkM in `Binsanity-lc`. 

Updates to Binsanity v0.2.8:

1. Adds error catching mechanisms for situations in which all bins pass initial quality checks thereby by-passing refinement. 
2. If `Binsanity-wf` or `Binsanity-lc` fail to complete a step the program now outputs an appropriate message indicating where exactly the program failed. We are still working on an automatic mechanism to allow you to pick up a run where the program fail. If the program fails during the refinment process or during the checkM stage please comment on the Binsanity google page [here](https://groups.google.com/forum/#!forum/binsanity) and I'll do my best to give you a work around so you don't have to run everything from the start. 

3. We added a docker image as an alternative installation method (this should alleviate some of the versioning issues we have had in the past when others have installed)

Check out the usage section for a more detailed run through of new features in BinSanity v.0.2.8

## Core BinSanity Scripts: ##
> More detailed descriptions of each script is given under the **Usage** section
* `Binsanity`
  * BinSanity implements Affinity Propagation to cluster contigs into putative genomes using contig coverage as an input
* `Binsanity-refine`
  * BinSanity-refine incorporates tetranucleotide frequencies, GC%, and optionally incorporates the coverage profile
* `Binsanity-wf`
  * Binsanity-wf runs Binsanity and Binsanity-refine sequentially to optimize cluster results
* `Binsanity-profile`
  * Binsanity-profile uses [featureCounts](http://bioinf.wehi.edu.au/featureCounts/) to produce the coverage profiles requires in Binsanity, Binsanity-refine, and Binsanity-wf
* `Binsanity-lc`
  * Binsanity-lc is written for large metagenomic assemblies (e.g >100,000 contigs) where Binsanity and Binsanity-refine become to memory intensive. It uses K-means to subset contigs based on coverage  before implementing Binsanity **

## Citation ##
Graham ED, Heidelberg JF, Tully BJ. (2017) BinSanity: unsupervised clustering of environmental microbial assemblies using coverage and affinity propagation. PeerJ 5:e3035 https://doi.org/10.7717/peerj.3035