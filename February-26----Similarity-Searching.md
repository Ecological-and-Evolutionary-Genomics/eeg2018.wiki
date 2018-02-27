# Sequence Alignment

### Information content of protein versus amino acid sequences
* Which is larger, 20^x or 4^(3x) ?
* Why would we use one versus the other?


***

<img src="https://upload.wikimedia.org/wikipedia/commons/d/df/Clustalw_seaview.png" width="800">

***
### Global vs Local alignment
* Why would we use one versus the other?

![](https://upload.wikimedia.org/wikipedia/commons/4/4b/Global-local-alignment.png)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/03/Alignment-Comparison-En.png/300px-Alignment-Comparison-En.png)

***
### The ecosystem of aligners
![](http://www.homolog.us/Tutorials/Tut-Img/Set6/1471-2105-13-238-1.jpg)

***

## Smith-Waterman
"The Smith-Waterman algorithm is guaranteed to find the best local alignment with respect to the given scoring for matches, mismatches, and spaces."

Worked example: http://vlab.amrita.edu/?sub=3&brch=274&sim=1433&cnt=1

Example scoring:
* match = +5  
* mismatch = -3  
* gap = -4  


![](http://www.hindawi.com/journals/ijrc/2012/752910.fig.003.jpg)

Diagonal means a match, up or sideways means insert gap in one or the other sequence.

For global alignments start at bottom right. For local alignment start at highest score.

## Substitution matrices
### Nucleotide
Can often assume equal substitution frequencies and you're not too wrong

![](http://www.ctu.edu.vn/~dvxe/Bioinformatic%20course/mod4/mod4_0_files/blastmatrix.png)

More details on vagaries of mutation frequencies: http://www.life.umd.edu/labs/delwiche/bsci348s/lec/NTSeqEvol.html

![](http://wiki.engageeducation.org.au/wp-content/uploads/2015/06/600px-Codontable2.gif)


### Amino Acid

To get a matrix, make a very good alignment of many protein sequences, then look at what the most likely substitutions are at different levels of similarity.

![](http://www.cs.tau.ac.il/~rshamir/algmb/98/scribe/html/lec03/img9.gif)

BLOSUM matrices with high numbers are designed for comparing closely related sequences, while those with low numbers are designed for comparing distant related sequences. BLOSUM80 uses sequences that were clustered if more than 80% identical.

![](https://upload.wikimedia.org/wikipedia/commons/5/52/BLOSUM62.gif)

PAM Matrices: PAM matrices are calculated by observing the differences in closely related proteins. One PAM unit (PAM1) specifies one accepted point mutation per 100 amino acid residues, i.e. 1% change and 99% remains as such.

## BLAST
"BLAST does not necessarily find the best local alignment, but the algorithm does find reasonable answers quickly."

![](http://petang.cgu.edu.tw/Bioinfomatics/MANUALS/NCBIblast/BLAST_algorithm.gif)

From the BLAST FAQ:

Q: What is the Expect (E) value?
The Expect value (E) is a parameter that describes the number of hits one can "expect" to see by chance when searching a database of a particular size. It decreases exponentially as the Score (S) of the match increases. Essentially, the E value describes the random background noise. For example, an E value of 1 assigned to a hit can be interpreted as meaning that in a database of the current size one might expect to see 1 match with a similar score simply by chance.

The lower the E-value, or the closer it is to zero, the more "significant" the match is. However, keep in mind that virtually identical short alignments have relatively high E values. This is because the calculation of the E value takes into account the length of the query sequence. These high E values make sense because shorter sequences have a higher probability of occurring in the database purely by chance.

The Expect value can also be used as a convenient way to create a significance threshold for reporting results. You can change the Expect value threshold on most BLAST search pages. When the Expect value is increased from the default value of 10, a larger list with more low-scoring hits can be reported.

## DIAMOND
"DIAMOND is a BLAST-compatible local aligner for mapping protein and translated DNA query sequences against a protein reference database. The speedup over BLAST is up to 20,000 on short reads at a typical sensitivity of 90-99% relative to BLAST depending on the data and settings."

Reduced amino acid alphabet  
![](http://docs.seqan.de/seqan/1.4.2-dox/img/ClusterReduction.png)

Spaced seeds
![](http://www.nature.com/nmeth/journal/v12/n1/images/nmeth.3176-SF1.jpg)

