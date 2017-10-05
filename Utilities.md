# Other Useful Scripts #
> ### Packaged with Binsanity are a series of other potentially useful scripts that may help with your bioinformatic workflow ###
------------------------------------------
> #### **`concat`** ####

* When conducting a phylogenomic analysis it is becoming increasingly common to build large phylogenetic trees using concatenated alignments of multiple conserved genes. Check out these papers: [1](https://doi:10.1038/nmicrobiol.2016.48), [2](https://doi:10.1128/AEM.01023-16), [3](https://doi.org/10.1016/S0168-9525(02)02744-0). 

   **_Why use a concatenated alignment in building a phylogenetic tree?_**
   <p>
          Concatenated gene trees can improve resolution of organismal phylogenies. Single gene tree suffer the  limitation that there could be few informative sites for differentiation, variable evolutionary rates in different lineages, and a single gene could be affected by horizontal gene transfer (HGT). Concatenating many sequence alignments (Many paper choose to use ribosomal proteins) can overcome some of these issues. The final phylogeny would then be a sort of consensus of the phylogenys for the genes used.
<p>

Usage is shown below:

```
usage: concat -f directory -e Alignment Extension --Prefix file linker -o output

    *****************************************************************************
    *********************************BinSanity***********************************
    **     The `concat` script is used to concatenate multiple sequence        **
    **     alignments for conducting a phylogenomic analysis. Note that you    **
    **     receive an error if there are any duplicate sequence ids in an      **
    **     alignment.
    *****************************************************************************

optional arguments:
  -h, --help  show this help message and exit
  -f          Specify directory where alignments are
  -e          Specify the extension for your alignments (must be in Fasta format)
  --Prefix    Specify the prefix that links your alignments (ex: if you have two alignments TOBG_RpL10, TOBG_RpL24, the --Prefix would be TOBG
  -o          Specify output file
  -N          Specify the minimum number of sequences needed to be included in concatenation```


