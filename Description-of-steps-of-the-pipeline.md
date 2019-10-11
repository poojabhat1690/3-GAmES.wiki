# 3' GAmES consists of the following steps:

This step involves trimming of adapters, trimming of low quality bases form the 5' end (in our experience 12 bases while using quantseq 3' end sequencing), selection of reads that run into poly(A) (>5As - denoting potential ends of transcripts), trimming of poly(A)s from the 3' end. 

## 2. Identification of priming sites

Poly(A) - trimmed reads are mapped to the genome and filtered using SLAMdunk/NextGenMapper (https://github.com/t-neumann/slamdunk). 

Priming sites were identified as genomic positions where 3' end of reads mapped. Consecutive sites were merged.  

## 3. Removal of internal priming sites 

Priming sites could arise due to priming of oligoDt to mRNA poly(A) tails or to long A stretches in the genome (Internal priming). 
![primingsites](https://user-images.githubusercontent.com/10447901/66650857-e4577400-ec31-11e9-8cc3-2cf72a097ecc.png){ width=50% }
![internalPriming](https://user-images.githubusercontent.com/10447901/66651390-2fbe5200-ec33-11e9-8bc0-3b8282f7a125.png)

To exclude internal priming sites, a threshold on the fraction of downstream As is imposted. Priming sites with <0.24 downstream A fraction (for sites with no upstream poly(A) site) and <0.36 downstream A fraction (for sites with upstream poly(A) signal). 

![strategy_internalPriming](https://user-images.githubusercontent.com/10447901/66651979-b9baea80-ec34-11e9-860a-d4630b58d635.png=20x20)

At the moment - known poly(A) signal for mammals and zebrafish are included in the list. 

## 4. Assigning to annotations

The identified and filtered 3' ends are overlapped with annotations provided by the user  in the following order UTR(ENSEMBL and RefSeq) --> Exon --> Intron.

Ends that do not overlap with any of the existing annotations (non-overlapping ends) are probed further. 

## 5. Identification of intergenic ends

RNAseq datasets provided by the user are used in order to probe for potential distal 3' ends. Genes with continuous downstream RNAseq signal are identified. Presence of non-overlapping ends (identified in the step above) are checked for in addition to presence of RNAseq signal. 

In case of presence of RNAseq and identified 3' ends; the corresponding end is annotated as an intergenic end. 

![intergenicEnds](https://user-images.githubusercontent.com/10447901/66652163-49f92f80-ec35-11e9-9c22-6fafeedb5ca9.png)

## 6. Identification of high confidence ends

In order to identify the most-used 3' ends/isoforms and to filter out spurious 3' ends - for each each gene, identified ends were ranked by counts and ends that did not exceed 10% of the total signal were removed. 

## 7. Creation of counting windows

The peaks obtained using 3' End sequencing are ~250nts wide. In order to distinguish between alternative 3' ends of the same gene - 250nt windows for each of the high confidence ends created. Counting windows are created for ENSEMBL annotations and merged with counting windows created using high confidence ends. Additional 250 nucleotide windows are also added for potentially poly adenylated non coding RNA species - "antisense, bidrectional_promoter_lncRNA, lincRNA, macro_lncRNA, processed_transcript, sense_intronic, sense_overlapping". 

These coordinates of these counting windows as 3' end isoforms to obtain 3' end isoform specific expression. 