The goal of this exercise is to practice downloading data and converting to from one format into another from the command line.

1\. Download the sratoolkit using the program wget (more detailed instructions here: https://ncbi.github.io/sra-tools/install_config.html). From your virtualbox home folder, this will download the files

    cd ~
    wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.8.2-1/sratoolkit.2.8.2-1-ubuntu64.tar.gz

2\. Unzip and unarchive the files using the program tar (-x=expand, -v=verbose, -z=unzip, -f=filename)

    tar -x -v -z -f sratoolkit.2.8.2-1-ubuntu64.tar.gz

3\. You should now be able to run the program, test it by running this:

    ~/sratoolkit.2.8.2-1-ubuntu64/bin/fastq-dump --help

4\. Find some files to download! Because the SRA is kind of a nightmare to work with, one lab has taken it upon themselves to help out the community. Go here and click 'Illumina MiSeq' to find all the runs that have used that instrument: https://gbnci-abcc.ncifcrf.gov/sra/index.php

Then use the search box to find a dataset of interest. I selected "Design Description" and typed "sea ice" in the search box. I clicked the first one there and inspected it. Now I want to download the reads. The sratoolkit uses the 'Run Accession' for download, so find that, it should look like this: SRRxxxxxx. I chose SRR6004925.

This program is very poorly document, but here are what the options mean:

  * --outdir=where to put output file
  * --skip-technical=skip non-biological sequences
  * --readids=include original read ids
  * --dumpbase=output DNA bases
  * --split-files=split paired end reads into different file
  * --clip=remove sequencing adapters.

Here's the line to run the command, make sure to replace SRRxxxxxx with your chosen run accession. 

    ~/sratoolkit.2.8.2-1-ubuntu64/bin/fastq-dump --outdir fastq --skip-technical --readids --dumpbase --split-files --clip SRRxxxxxx

Your files should then be in the folder ~/fastq. If it was a paired-end sequencing run, you should have two files, otherwise one. To check, do this:

    ls -l ~/fastq
    
5\. Now we're going to practice converting file types on the command line. FASTQ is the de facto standard for high throughput sequence information because it includes the metadata (line 1), the sequence (line 3), and the quality scores (line 4). It is a terrible, terrible format, but we have to live with it. Here you're going to try the seemingly simple task of converting FASTQ format into a fake-FASTA format.

*example of FASTQ format: https://en.wikipedia.org/wiki/FASTQ_format*  

    @EAS54_6_R1_2_1_413_324  
    CCCTTCTTGTCTTCAGCGTTTCTCC  
    +  
    ;;3;;;;;;;;;;;;7;;;;;;;88  
    @EAS54_6_R1_2_1_540_792  
    TTGGCAGGCCAAGGCCGATGGATCA  
    +  
    ;;;;;;;;;;;7;;;;;-;;;3;83  

*desired fake-FASTA format, with id and sequence separated by tab character (\t).*

    >EAS54_6_R1_2_1_413_324	CCCTTCTTGTCTTCAGCGTTTCTCC  
    >EAS54_6_R1_2_1_540_792	TTGGCAGGCCAAGGCCGATGGATCA  

Some useful commands might include `grep`, `cut`, `paste`, and `tr`

6\. Your script from [Exercise 1](https://github.com/Ecological-and-Evolutionary-Genomics/eeg2018/wiki/Exercise-1---Jan-29---bash-shell-introduction) should be able to use the output from this script to sort the sequences by ID and count the number of unique sequences.

7\. Figure out how to convert fake-FASTA format into real FASTA format

*desired FASTA format, with id and sequence separated by newline character (\n). Real FASTA format is shown here: https://en.wikipedia.org/wiki/FASTA_format*

    >EAS54_6_R1_2_1_413_324  
    CCCTTCTTGTCTTCAGCGTTTCTCC  
    >EAS54_6_R1_2_1_540_792  
    TTGGCAGGCCAAGGCCGATGGATCA  

8\. Commit your script to your repository (should be named `exercise2/FirstName.sh`).

9\. If you run into trouble, look in the [[Exercise 2|https://github.com/rec3141/eeg2016/tree/master/exercise2]] repository for other solutions.