# Genome Annotation

Once you have your genome in as few scaffolds as possible, it's time to find out what it encodes. There are many software packages or servers that will do this automatically or semi-automatically.

The most basic pipeline will do the following:

    1. Find open reading frames (ORFs), which become gene candidates
    2. Find RNA genes (tRNAs, rRNAs)
    3. Identify gene candidates by comparison to a database of known genes
    4. Output the files in a useful format (GBK, FASTA, etc.)

More advanced pipelines may do any or all of the following:  

    1. Find mobile genetic elements, plasmids, transposons, phages, tandem repeats, etc.
    2. Find regulatory elements, ribosomal binding sites, signal peptides, CRISPRs, etc.
    3. Built-in analyses or visualizations


A list of Bacterial Annotation pipelines: http://thegenomefactory.blogspot.com/2013/03/bacterial-genome-annotation-systems.html

A review of Bacterial Annotation pipelines: http://bib.oxfordjournals.org/content/14/1/1.full



## RAST (Rapid Annotation of microbial genomes using Subsystems Technology)

#### RAST is the basis of MG-RAST and is a longstanding annotation tool for bacteria. It uses existing reference genomes and a database of "subsystems" (e.g. metabolic pathways) called The SEED to enhance the annotation.

RAST Citation: http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3965101/

Overbeek R, Olson R, Pusch GD, et al. The SEED and the Rapid Annotation of microbial genomes using Subsystems Technology (RAST). Nucleic Acids Research. 2014;42(Database issue):D206-D214. doi:10.1093/nar/gkt1226.

<img src="http://www.nature.com/article-assets/npg/srep/2015/150210/srep08365/images_hires/m685/srep08365-f2.jpg">

<img src="http://image.slidesharecdn.com/rkaevergeen2015phantomefinalweb-150802164643-lva1-app6891/95/the-opera-of-phantome-version-20-presented-at-the-21st-biennial-evergreen-phage-meeting-30-638.jpg?cb=1438534425">


### The RAST pipeline implements the following steps to annotate a prokaryotic genome:


1. Identify the selenoproteins and pyrrolysoproteins

2. Ab initio ORF calling using GLIMMER3

<img src="http://www.mathworks.com/help/bioinfo/ref/function_seqshoworfs_ex1.gif">

3. Generate an estimate of the 30 closest phylogenetic neighbors using the ORFs

4. Identify the tRNA and rRNA genes

<img src="http://www.bx.psu.edu/~ross/workmg/RNAProcessingCh12_files/image002.png">

5. Identify gene candidates using signature amino-acid k-mers against a database, promote these to Protein Encoding Genes (PEGs)

6. Iteratively retrain GLIMMER3 on the PEGs

7. Remaining gene candidates are retained if they are similar to any protein in the 30 closest neighbors

8. Remaining gene candidates that do not significantly overlap an existing gene call are also included

9. Gene fragments (possibly frameshifts -- either real or artifactual) are detected by comparing with the template genes in the 30 nearest neighbors

10. Any DNA stretches longer than 1500 bp that do not contain a gene are ‘backfilled’ with gene candidates by comparing them with the proteins from the 30 nearest neighbors

11. Functions are assigned to products of genes without k-mer-based assignments

12. If a gene candidate has not been assigned a subsystem-based functional role, and it has flanking genes with subsystem-based functional roles, then it is compared with its nearest neighbors. If all three genes are bidirectional best hits (BBHs) to the corresponding set of three genes in a neighboring genome, then the current assignment is replaced by the subsystem-based functional role from the neighboring genome.

13. Missed genes are identified by examining remaining gaps flanked by genes that are BBHs to genes that are in subsystems in a neighboring genome

14. Gene candidates that do not have subsystem or BLAST support and are embedded within another gene, significantly overlap a gene or are extremely short (<90 nt) are removed

15. Subsystem analyses and initial metabolic reconstructions are performed

16. Pairs of close bidirectional best hits (PCBBHs) are computed against genomes in the PubSEED

17. Genome data are exported in GenBank, EMBL, GFF3, GTF, Excel and tab-delimited formats.


## Exercise 8: Annotate your genome using RAST

- Install MyRAST, a GUI application that submits your genome to the RAST webserver and outputs the results to your computer, including some built-in visualizations. There are MacOSX and Windows versions, here I use the Ubuntu version for BioLinux 8.

        #it requires an old package, so we need to add it to our packages list in BioLinux
        (echo deb http://de.archive.ubuntu.com/ubuntu/ lucid main restricted universe multiverse; echo deb http://de.archive.ubuntu.com/ubuntu/ lucid-updates main restricted universe multiverse; echo deb http://security.ubuntu.com/ubuntu lucid-security main restricted universe multiverse) | sudo sh -c 'cat >>/etc/apt/sources.list'

        sudo add-apt-repository ppa:bitcoin/bitcoin

        #then update the sources list
        sudo apt-get update

        #then we can install the dependencies
        sudo apt-get install blast2 libwxgtk2.8-0 libxml2 libdb4.8 libdb4.8-dev libdb4.8++-dev

        # you might have to do
        sudo apt-get -f install

        #download the MyRast packages
        wget http://blog.theseed.org/downloads/myrast-runtime_1.0-1ubuntu1_amd64.deb
        wget http://blog.theseed.org/downloads/myrast_33-1ubuntu2_amd64.deb

        #install them using dpkg
        sudo dpkg -i myrast-runtime_1.0-1ubuntu1_amd64.deb
        sudo dpkg -i myrast_33-1ubuntu2_amd64.deb

- if you're on a Mac and ssh'ing into the BioLinux VM, you can exit and re-login with `ssh -Y -p2222 manager@localhost` and it will use the XWindows system to show you the GUI. Otherwise you need to be within the BioLinux GUI.

- run MyRast as `myrast`

- Analyse a genome
  - Click `Process new genome`
  - Find the FASTA output file from your SPAdes assembly: e.g. `~/exercise8/spades-run1/scaffolds.fasta`
  - Click `Start Processing`
  - Click `View Processed Genome` when it is available after 5-10 minutes
  - Upload a screenshot from your processed genome when it is ready to the Exercise8 folder on github

