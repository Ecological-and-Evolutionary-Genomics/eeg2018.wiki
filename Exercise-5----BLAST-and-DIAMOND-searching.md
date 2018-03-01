## GOAL
The goal of this exercise is to use the command-line BLAST and DIAMOND programs to do similarity searching in order to identify a set of unknown sequences. As inputs you will use the metagenome sequences you downloaded from BaseSpace in Exercise 2. The reference database is a collection of 550,000 manually curated protein sequences known as Swiss-Prot. Each program will search for the best matches in Swiss-Prot for each of the 105,000 input sequences in the metagenome. One of them finishes quickly, the other does not.


## SWISS-PROT

"<a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC102476/">SWISS-PROT</a> is a curated protein sequence database which strives to provide a high level of annotation (such as the description of the function of a protein, its domains structure, post-translational modifications, variants, etc.), a minimal level of redundancy and high level of integration with other databases."



### Questions:

1. What are alternative databases that could be used?  

2. What are the pros and cons of using Swiss-Prot versus another database?

        # make a new directory for Exercise 4 and go there

        mkdir ~/exercise5
        cd ~/exercise5

        # make a soft link to the metagenomic data you downloaded in Exercise 2

        ln -s ~/exercise2/*.fastq ./

        # make sure your sequences are here

        ls -l

        # download the Swiss-Prot database by ftp, about 70Mb  

        wget ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.fasta.gz  

        # unzip the file  

        gunzip uniprot_sprot.fasta.gz  

### BLAST

The Basic Local Alignment Search Tool (BLAST, which is among <a href="http://www.nature.com/news/the-top-100-papers-1.16224">the most highly cited papers of all time</a>) is a workhorse amongst biologists because of its usefulness and ease of use. For a few queries, you can use the web interface at <a href="https://blast.ncbi.nlm.nih.gov/Blast.cgi">NCBI-BLAST</a> but for a larger number of sequences it is necessary to search against a local database downloaded to your computer. The BLAST suite is pre-installed on BioLinux.

There are several different varieties of BLAST for different types of searches:  
1. BLASTN: searches a nucleotide sequence against a nucleotide database  
2. BLASTP: searches a protein sequence against a protein database  
3. BLASTX: translates a nucleotide sequence into all 6 frames of reference and searches against a protein database  
4. TBLASTN: searches a protein sequence against against a nucleotide database that has been translated in all 6 frames of reference
5. TBLASTX: translates a nucleotide sequence into all 6 frames of reference and searches against a nucleotide database that has been translated in all 6 frames of reference  

<img src="http://www.davidmoore.org.uk/21st_Century_Guidebook_to_Fungi_PLATINUM/Guidebook_images/Ch18_Fig17_searching_for_ORFs.jpg" width=300>


        # make a BLAST-formatted version of the Swiss-Prot database, should take less than a minute
        # the -parse_seqids flag is necessary if you later want to search the database by sequence identifier (you do)

        makeblastdb -in uniprot_sprot.fasta -out uniprot_sprot -dbtype prot -hash_index -parse_seqids  

        # BLAST only takes FASTA input so use your FASTQ to FASTA converter from exercise2
        # or here is an awk 1-liner:
        # awk 'BEGIN{P=1}{if(P==1||P==2){gsub(/^[@]/,">");print}; if(P==4)P=0; P++}' mysequences.fastq > mysequences.fasta

        # This command runs blastX, because we have nucleotide sequences we want to search in protein space (swissprot)
        # in BLAST parlance, the 'query' is the sequence you want to identify
        # while 'subject' is a sequence in the reference database
        # the ampersand (&) at the end of the line tells bash to put the command into the background, 
        # the same as doing Ctrl-Z and typing 'bg'. To bring it back into the foreground type 'fg'

        # another way to run multiple programs at once is to use 'screen'. The screen command opens a virtual terminal inside your terminal, explained in the following diagram:

![](https://memegenerator.net/img/instances/500x/78077742/yo-dawg-i-heard-you-like-screens-so-i-put-a-screen-under-your-screen-so-you-can-use-your-screen-whil.jpg)

        # to open a new screen, type 'screen'. To escape from the screen and go back to your normal window, type 'control-a d'. to get back into your screen, type 'screen -r'. This is very handy when you might need to close the terminal window you're working in, for example if you're running commands that take a long time on the supercomputer.

        # you'll have to change this command to use your own fasta file

        blastx -query mysequences.fasta -db uniprot_sprot -out blastx_output.csv -outfmt 6 2>&1    

        # BLAST can output its results in many different formats, do 'blastx -help' for more options
        # output format #6 is a tab-separated table with the following selections by default:
        # qseqid, sseqid, pident, length, mismatch, gapopen, qstart, qend, sstart, send, evalue, bitscore

        # Which translate into the following parameters:
        # Query Seq-id, Subject Seq-id, Percentage of identical matches, Alignment length, Number of mismatches, ...
        # Number of gap openings, Start of alignment in query, End of alignment in query, Start of alignment in subject, ...
        # End of alignment in subject, Expect value, Bit score

        # Here's an example of the output:
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|Q9QU30|CAPSD_TTVB1	51.11	45	22	0	149	15	423	467	3e-09	55.5
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|Q0AJ68|TRMB_NITEC	40.00	40	21	1	137	18	168	204	0.28	31.6
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P40256|PRIO_PONPY	37.14	35	20	1	116	18	135	169	3.8	28.1
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P67986|PRIO_CEREN	32.50	40	25	1	116	3	138	177	4.8	27.7
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P67987|PRIO_CEREL	32.50	40	25	1	116	3	138	177	4.8	27.7
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|B0FYL5|PRIO_VULLA	34.29	35	21	1	116	18	139	173	6.5	27.3
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P40258|PRIO_SAISC	34.29	35	21	1	116	18	142	176	6.8	27.3
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P79141|PRIO_CAMDR	34.29	35	21	1	116	18	138	172	7.1	27.3
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P23907|PRIO_SHEEP	34.29	35	21	1	116	18	138	172	7.8	27.3
        # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1	sp|P49927|PRIO_PIG	34.29	35	21	1	116	18	139	173	7.9	27.3

## DIAMOND

<a href="https://github.com/bbuchfink/diamond">DIAMOND</a> is a program that uses a number of optimizations to make searching against a protein database very quick without reducing the quality very much. It can be up to 20,000 times faster than BLAST.

    # download DIAMOND from github  

    wget https://github.com/bbuchfink/diamond/releases/download/v0.9.18/diamond-linux64.tar.gz
    tar xzf diamond-linux64.tar.gz

    # you can install diamond to a directory in your path, e.g.
    # sudo cp diamond /usr/bin/diamond

    # or you can add diamond to your PATH variable, e.g.
    # PATH=$PATH:`pwd`

    # or you need to specify exactly where to call the program by using an absolute or relative path, e.g.
    # ./diamond
    # or
    # ~/exercise/diamond
    # or
    # /home/manager/exercise5/diamond

    # make a DIAMOND-formatted version of the Swiss-Prot database, should take a minute or two  

    ./diamond makedb --in uniprot_sprot.fasta -d uniprot_sprot

    # this is the DIAMOND-equivalent of running BLASTX -- except DIAMOND will take FASTQ files

    ./diamond blastx -d uniprot_sprot -q mysequences.fastq -a diamond_output

    # DIAMOND outputs its results to its own compressed format
    # to get results in a BLAST-equivalent format use the `view` command

    ./diamond view -a diamond_output.daa -o diamond_output.csv

## What now?

Now that you have the best matches to each query sequence in the Swiss-Prot database, there are many things you can do. The first thing may be to identify the functions of the proteins, or the taxonomy of the best hits to try and infer the taxa present in the metagenome. To get the annotation for each match, use the `Subject seq-id` column as an input into the BLAST program called `blastdbcmd`.

    # cut out the second column and save it into a new file

    cut -f2 diamond_output.csv > diamond_acc.txt

    # run `blastdbcmd` with the -entry_batch command to tell it you'll be giving it a list of accessions
    # otherwise it expects a single identifier
    # the -outputfmt flag tells it to output just the annotation for each matching sequence
    # more details about output formats can be found in `blastdbcmd -help`

    blastdbcmd -db uniprot_sprot -entry_batch diamond_acc.txt -out diamond_output.txt -outfmt '%t'

## Homework

To complete Exercise 4, provide a script that produces a list of all of the proteins in the Swiss-Prot database that have matches in the metagenomic dataset with an e-value of less than 1e-10, along with their annotations. Deposit the script to the github repository with your name under `exercise5`. I strongly recommend reading the <a href="https://github.com/bbuchfink/diamond">DIAMOND user manual</a> to learn about more the options that are available. 