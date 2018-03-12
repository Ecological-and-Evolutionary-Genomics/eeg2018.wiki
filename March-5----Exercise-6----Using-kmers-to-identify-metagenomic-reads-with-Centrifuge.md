# Metagenomic Classification

## BLAST/MEGABLAST

"Mega BLAST uses the greedy algorithm for nucleotide sequence alignment search. This program is optimized for aligning sequences that differ slightly as a result of sequencing or other similar "errors". When larger word size is used (see explanation below), it is up to 10 times faster than more common sequence similarity programs. Mega BLAST is also able to efficiently handle much longer DNA sequences than the blastn program of traditional BLAST algorithm."

## MetaPhlan

"Starting from the 2,887 genomes available from the Integrated Microbial Genomes (IMG) system (2011 July), we identified more than 2 million potential markers from which we selected a subset of 400,141 genes most representative of each taxonomic unit. The resulting catalog spans 1,221 species with 231 (s.d. 107) markers per species and >115,000 markers at higher taxonomic levels (available at http://huttenhower.sph.harvard.edu/metaphlan/). The MetaPhlAn classifier compares each metagenomic read from a sample to this marker catalog to identify high-confidence matches. This can be done very efficiently, as the catalog contains only ~4% of sequenced microbial genes, and each read of interest has at most one match due to the markers' uniqueness."

## Naive Bayesian Classifier

"A naive Bayes classifier (NBC) is based on applying Bayes’s theorem assuming that each feature in the classification is independent of each other. This strong independence assumption is the naivity of the algorithm, but the NBC has been shown to perform well in complex situations."

## <a href="http://genomebiology.biomedcentral.com/articles/10.1186/gb-2014-15-3-r46">kraken</a>

"Kraken is a new sequence classification tool whose accuracy is comparable to the best sequence classification techniques, and whose speed far exceeds both classifiers and abundance estimation programs. This speed advantage derives in large part from the use of exact-match database queries of k-mers, rather than inexact alignment of sequences. Its accuracy is made possible by the very large and still-growing number of sequenced microbial genomes, currently numbering over 8,500, which makes it likely that very similar sequences from a given species have been seen before. Through the use of a novel algorithm to process the disparate results returned by its database, Kraken is able to achieve genus-level sensitivity and precision that are very similar to that obtained by the fastest BLAST program, Megablast."

"At the core of Kraken is a database that contains records consisting of a k-mer and the LCA of all organisms
whose genomes contain that k-mer. This database, built using a user-specified library of genomes, allows a quick
lookup of the most specific node in the taxonomic tree that is associated with a given k-mer. Sequences are classified by querying the database for each k-mer in a sequence, and then using the resulting set of LCA taxa to determine an appropriate label for the sequence. Sequences that have no kmers in the database are left unclassified by Kraken. By default, Kraken builds the database with k = 31, but this value is user-modifiable."

## [Centrifuge](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5131823/)

Centrifuge is essentially an update of kraken. "Centrifuge is a novel microbial classification engine that enables rapid, accurate, and sensitive labeling of reads and quantification of species on desktop computers. The system uses an indexing scheme based on the Burrows-Wheeler transform (BWT) and the Ferragina-Manzini (FM) index, optimized specifically for the metagenomic classification problem. Centrifuge requires a relatively small index (4.2 GB for 4078 bacterial and 200 archaeal genomes) and classifies sequences at very high speed, allowing it to process the millions of reads from a typical high-throughput DNA sequencing run within a few minutes. Together, these advances enable timely and accurate analysis of large metagenomics data sets on conventional desktop computers. Because of its space-optimized indexing schemes, Centrifuge also makes it possible to index the entire NCBI nonredundant nucleotide sequence database (a total of 109 billion bases) with an index size of 69 GB, in contrast to k-mer-based indexing schemes, which require far more extensive space."

"Most of the current metagenomics classification programs either suffer from slow classification speed, a large index size, or both. For example, machine-learning-based approaches such as the Naive Bayes Classifier (NBC) (Rosen et al. 2008) and PhymmBL (Brady and Salzberg 2009, 2011) classify <100 reads per minute, which is too slow for data sets that contain millions of reads. In contrast, the pseudoalignment approach employed in Kraken (Wood and Salzberg 2014) processes reads far more quickly, more than 1 million reads per minute, but its exact k-mer matching algorithm requires a large index. For example, Kraken's 31-mer database requires 93 GB of memory (RAM) for 4278 prokaryotic genomes, considerably more memory than today's desktop computers contain."

## [Kaiju](http://kaiju.binf.ku.dk/)

Kaiju is basically centrifuge for protein sequences.

"Kaiju is a program for sensitive taxonomic classification of high-throughput sequencing reads from metagenomic whole genome sequencing or metatranscriptomics experiments.

Each sequencing read is assigned to a taxon in the NCBI taxonomy by comparing it to a reference database containing microbial and viral protein sequences. By using protein-level classification, Kaiju achieves a higher sensitivity compared with methods based on nucleotide comparison.

Reads are translated into amino acid sequences, which are then searched in the database using a modified backward search on a memory-efficient implementation of the Burrows-Wheeler transform, which finds maximum exact matches (MEMs), optionally allowing mismatches in the protein alignment.

The search can process up to millions of reads per minute using, for example, only 10 GB RAM with a reference database comprising 4821 complete microbial genomes."



## Exercise 6
In this exercise you will use `centrifuge` to taxonomically identify metagenomic reads using kmers. 

<a href="http://www.ccb.jhu.edu/software/centrifuge/manual.shtml">centrifuge manual</a>

1. Download and install centrifuge

        #setup directory
        mkdir ~/exercise6
        cd ~/exercise6

        #download from source
        wget https://github.com/infphilo/centrifuge/archive/v1.0.3.tar.gz
        tar -xvzf v1.0.3.tar.gz

        #compile centrifuge from source
        cd centrifuge-1.0.3

        #install prereqs
        wget http://ftp-trace.ncbi.nlm.nih.gov/sra/ngs/2.9.0/ngs-sdk.2.9.0-linux.tar.gz
        wget http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.0/sratoolkit.2.9.0-ubuntu64.tar.gz
        tar xvzf ngs-sdk.2.9.0-linux.tar.gz
        tar xvzf sratoolkit.2.9.0-ubuntu64.tar.gz

        make USE_SRA=1 NCBI_NGS_DIR=./ngs-sdk.2.9.0-linux NCBI_VDB_DIR=./sratoolkit.2.9.0-ubuntu64
        #takes a few minutes
        cd ..

        #test
        ./centrifuge-1.0.3/centrifuge --version

        # download the LARGE (4.4 Gb) centrifuge database of Bacteria and Archaea
        screen wget ftp://ftp.ccb.jhu.edu/pub/infphilo/centrifuge/data/p_compressed.tar.gz
        tar -xvzf p_compressed.tar.gz


2. Run centrifuge on a sample from the SRA. You can use the same SRR# as in Exercise 2 if it is a shotgun metagenomics ("whole genome sequencing") library and not an amplicon sequencing library.

        ./centrifuge-1.0.3/centrifuge -x p_compressed --sra-acc SRRXXXXXXX -S output_classification.tsv

        # this will also output a summary file of classified reads called `centrifuge_report.tsv`

3. Visualize the results in `pavian` using R. If you're in headless mode, open up the BioLinux GUI now.

        # open R
        R

        # install pavian
        options(repos = c(CRAN = "http://cran.rstudio.com"))
        install.packages("remotes")
        remotes::install_github("rec3141/pavian")

        #To run Pavian from R, type

        pavian::runApp(port=5000)

        # Pavian will then be available at http://127.0.0.1:5000 in the web browser of you choice.

4. Analyse the results in Pavian... how many classified versus unclassified? How does the phylogenetic distribution look?

>     Supported formats
>     pavian natively supports the Kraken and MetaPhlAn-style report formats. In extension, you can use Centrifuge results by running centrifuge-kreport on Centrifuge output files, and Kaiju results by running kraken-report on Kaiju output files(see issue #11).

5. For homework, analyse the same sequences using the Kaiju webserver. How do the two methods compare in their assignments?

6. Once you're sure it worked, you can delete the files associated with the database if you won't be needing them again

        rm p_compressed*
