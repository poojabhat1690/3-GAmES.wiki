# 3' GAmES consists of the following steps:


## 1. Pre-processing

This step involves trimming of adapters, trimming of low quality bases form the 5' end (in our experience 12 bases while using quantseq 3' end sequencing), selection of reads that run into poly(A) (>5As - denoting potential ends of transcripts), trimming of poly(A)s from the 3' end. 

## 2. Identification of priming sites

Poly(A) - trimmed reads are mapped to the genome and filtered using SLAMdunk/NextGenMapper (https://github.com/t-neumann/slamdunk). 

Priming sites were identified as genomic positions where 3' end of reads mapped. Consecutive sites were merged.  

## 3. Removal of internal priming sites 

Priming sites could arise due to priming of oligoDt to mRNA poly(A) tails or to long A stretches in the genome (Internal priming). To exclude the latter, a thresold on the fraction of downstream As is imposted. Priming sites with <0.24 downstream A fraction (for sites with no upstream poly(A) site) and <0.36 downstream A fraction (for sites with upstream poly(A) signal). 

At the moment - known poly(A) signalfor mammals and zebrafish are included in the list. 

## 4. Assigning to annotations
## 5. Identification of intergenic ends
## 6. Identification of high confidence ends
## 7. Creation of counting windows