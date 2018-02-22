## Setup

* This tutorial follows the basic [Schloss Lab MiSeq Standard Operating Procedures Tutorial](http://www.mothur.org/wiki/MiSeq_SOP). Follow along there for more details about each command. For help with any command, use the mothur website or type the command with 'help' e.g. `make.contigs(help)`. This tutorial only uses one sample and does not make use of 'groups', see the SOP for more details on running multiple samples simultaneously.

This tutorial assumes you are using BioLinux8.

* Update mothur (default sudo password is 'manager')

        mkdir ~/exercise4
        cd ~/exercise4
        wget https://github.com/mothur/mothur/releases/download/v1.36.1/Mothur.linux_64.zip
        unzip Mothur.linux_64.zip
        cd mothur
        #sudo cp mothur /usr/bin/mothur #this overwrites the built-in mothur in BioLinux
        #sudo cp uchime /usr/bin/uchime #this overwrites the built-in uchime in BioLinux
        cd ~/exercise4
        mv mothur mothur-source
        mv mothur-source/mothur ./mothur
        cp mothur ~/exercise4/

* Download Schloss Lab data  

        wget http://www.mothur.org/w/images/d/d6/MiSeqSOPData.zip
        unzip MiSeqSOPData.zip
        cp ./MiSeq_SOP/F3D0* ./

* Download SILVA bacterial database  

        wget http://www.mothur.org/w/images/9/98/Silva.bacteria.zip
        unzip Silva.bacteria.zip
        ln silva.bacteria/silva.bacteria.fasta ./  #makes a hard link to the same file to avoid wasting space

* Download RDP training set formatted for mothur  

        wget http://www.mothur.org/w/images/5/59/Trainset9_032012.pds.zip
        unzip Trainset9_032012.pds.zip

## Phylotyping
**Identifying reads by comparing them to a database of known sequences**

- make a new text file called `stability.files` to hold the names of our fastq files (you can use `pico`)

         F3D0	F3D0_S188_L001_R1_001.fastq	F3D0_S188_L001_R2_001.fastq

- run the mothur command line interface `./mothur`

- reduce error by creating contigs from your forward and reverse reads. the more they overlap the better.  

        make.contigs(file=stability.files)

- this outputs several files  

        stability.trim.contigs.fasta   # trimmed contigs in fasta format
        stability.trim.contigs.qual    # base by base quality calls on contigs
        stability.contigs.report       # combined sequence report
        stability.scrap.contigs.fasta  # contigs not passing quality controls
        stability.scrap.contigs.qual   # quality calls on bad contigs
        stability.contigs.groups       # group membership of each new contig

- summarize the output contigs  

        summary.seqs(fasta=stability.trim.contigs.fasta)

- trim sequences that don't match expected lengths  

        screen.seqs(fasta=stability.trim.contigs.fasta, maxambig=0, maxlength=275)

- the output files from screen.seqs:  

        stability.trim.contigs.good.fasta   # good contigs
        stability.trim.contigs.bad.accnos   # accession numbers for bad contigs

- show `current` files... you can use these as shortcuts for writing the full file name  

        get.current()

- it is computationally wasteful to work with identical sequences, so get rid of them (mothur will remember that they exist)  

        unique.seqs(fasta=stability.trim.contigs.good.fasta)

- count up the sequences to make future calculations easier. "generate a table where the rows are the names of the unique sequences and the columns are the names of the groups. The table is then filled with the number of times each unique sequence shows up in each group."  

        count.seqs(name=stability.trim.contigs.good.names)

- summarize again  

        summary.seqs(count=stability.trim.contigs.good.count_table)

- we want a good database to align our sequences to, the smaller the better. this will output a trimmed database starting with a full-length 16S database. if you have your primer sequences you can make your own database. here we use the start and end positions for the primers used by the Schloss lab.  

        pcr.seqs(fasta=silva.bacteria.fasta, start=11894, end=25319, keepdots=F)

- rename the output database using the system command `mv` 

        system(mv silva.bacteria.pcr.fasta silva.v4.fasta)

- summarize  

        summary.seqs(fasta=silva.v4.fasta)

- let's align our sequences to the database  

         align.seqs(fasta=stability.trim.contigs.good.unique.fasta, reference=silva.v4.fasta)

- summarize  

        summary.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table)

- clean up  

        screen.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table, summary=stability.trim.contigs.good.unique.summary, start=1968, end=11550, maxhomop=8)

---
BUG ALERT
- There is a bug in mothur (at least in v1.36.1)... if you get an error that says you have duplicate sequences names in your count_table file, remove the last line which has been duplicated. 

- You can suspend mothur (or any other program) by typing Ctrl-Z. When you want to go back to it, type `fg` for 'foreground'. If you want to leave it in the background, type `bg` for background. PS Don't leave things running in the background that are never going to finish, make sure to close out of them by doing Ctrl-C.

- If you use pico to edit the file, you can type Ctrl-W and then Ctrl-V to go to the last line, then type Ctrl-K to delete it and Ctrl-X to save the file.

        pico stability.trim.contigs.good.good.count_table

- Or, simply do  

        uniq stability.trim.contigs.good.good.count_table > tmp
        mv tmp stability.trim.contigs.good.good.count_table
---

- summarize  

        summary.seqs(fasta=current, count=current)

- filter sequences to remove any bases that don't match the reference database

        filter.seqs(fasta=stability.trim.contigs.good.unique.good.align, vertical=T, trump=.)

- filter to remove duplicated sequences again

        unique.seqs(fasta=stability.trim.contigs.good.unique.good.filter.fasta, count=stability.trim.contigs.good.good.count_table)

- precluster sequences to remove some sequencing error  

        pre.cluster(fasta=stability.trim.contigs.good.unique.good.filter.unique.fasta, count=stability.trim.contigs.good.unique.good.filter.count_table, diffs=2)

- remove chimeras  

        chimera.uchime(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.count_table, dereplicate=t)
        remove.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.fasta, accnos=stability.trim.contigs.good.unique.good.filter.unique.precluster.denovo.uchime.accnos)

- classify sequences using the RDP training set downloaded earlier. The cutoff of 80 selects only the best matches. If doing phylotyping prior to OTU clustering it is probably a good idea to set this much lower to catch all of the matches.

        classify.seqs(fasta=stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.fasta, count=stability.trim.contigs.good.unique.good.filter.unique.precluster.uchime.pick.count_table, reference=trainset9_032012.pds.fasta, taxonomy=trainset9_032012.pds.tax, cutoff=80)

- commit the summary file (stability.trim.contigs.good.unique.good.filter.unique.precluster.pick.pds.wang.tax.summary) to github under `exercise4` as `NAME.tax.summary`

- Visualize your results at my website! Go to http://cryomics.org/sedna and drag-and-drop your .tax.summary file onto the globe. Browse the globe and identify some of the taxa you found. Each dot represents a taxonomic group -- the size of the dots represents the relative abundance of that group.


