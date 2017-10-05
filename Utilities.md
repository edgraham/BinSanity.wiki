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
  -N          Specify the minimum number of sequences needed to be included in concatenation
```

> **EXAMPLE** 

<p>

if you have three alignment files calle `alignment_ribosomal1.aln`, `alignment_ribosomal2.aln`, and `ribosomal3.aln` with the following contents:

```
$ head *aln
==> alignment_ribosomal1.aln <==
>Org1
ACGTACTGTGCGTCATGCA
>Org3
AA--ACGTATG--CCC-TA
>Org4
AA-GTCATA------CATT
==> alignment_ribosomal2.aln <==
>Org1
TCGTTC-GCGTCAGG----CA
>Org2
TCGTT--ACGTATG-CCTAGA
>Org3
TCGATCA--CGTATGCCTAGA
==> alignment_ribosomal3.aln <==
>Org1
ACGAAC-GCGA-AG-T-C-CA
>Org2
ACGA-A-GCGTATG--CCTAGA
>Org3
AC-AACAGCC-TATGCCT--A
```
And you wanted to concatenate your alignments by running the following command, specifying that sequence record needs to be in at least two of the files to be included in the final output:
`concat -f . -e .aln --Prefix alignment -o concatenated_riboalign.aln -N 2`

The final file would look like:

```
$ head concatenated_riboalign.aln
>Org1
ACGTACTGTGCGTCATGCA-TCGTTC-GCGTCAGG----CA-ACGAAC-GCGA-AG-T-C-CA
>Org2
--------------------TCGTT--ACGTATG-CCTAGA-ACGA-A-GCGTATG--CCTAGA
>Org3
AA--ACGTATG--CCC-TA-TCGATCA--CGTATGCCTAGA-AC-AACAGCC-TATGCCT--A

```
> #### **`get-ids`** ####

* This script is built to generate a file containing contig id's of all contigs greater than a specified size threshold. The output file from this is needed to run Binsanity-profile and can be used as input for the `--ids` flag. 
Usage is shown below:

```
usage: get-ids -f directory/with/fasta -l fasta/file/ -o outputName -x contig/length

    *****************************************************************************
    *********************************BinSanity***********************************
    **    The `get-ids` script is built to generate a file containing contig   **
    **    names of all contigs greater than size the size indicated by `-x`    **
    **    for input into Binsanity-profile.                                    **
    *****************************************************************************

optional arguments:
  -h, --help  show this help message and exit
  -f          Specify the directory containing fasta file
  -o          Specify the output file
  -l          Specify fasta file
  -x          Specify minimum length to be incorporated
```

This will output a tab delimited file with contig ids like this:

```
contig_1
contig_2
contig_8
contig_9
```