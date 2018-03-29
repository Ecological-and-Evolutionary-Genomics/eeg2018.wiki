[Research Computing Services](https://www.gi.alaska.edu/research-computing-systems) (formerly the Arctic Region Supercomputing Center) is a high-performance computer (HPC) cluster based in the Geophysical Institute. You can get *free* access for your projects if you're UAF-affiliated.


![](https://github.com/Ecological-and-Evolutionary-Genomics/eeg2018/raw/master/wiki/Screen%20Shot%202018-03-26%20at%202.57.04%20PM.png)

## Test it out
- login to chinook

        ssh <userid>@chinook.alaska.edu
        cd /import/c1/MSL464/<userid>
        mkdir exercise8
        cd exercise8

- RCS uses a queueing system called 'slurm' to organize jobs and run them in order based on priority

- make a slurm job in text editor:  

        nano srun-example.sh

- it has to have a specific format. enter the following text. 'partition' tells it which partition to run it on, 'ntasks' and 'tasks-per-node' tells it how many threads/CPUs it will need per node.

```
#!/bin/bash
#SBATCH --partition=debug
#SBATCH --ntasks=24
#SBATCH --tasks-per-node=24
#If running on the bio or analysis queue add:
#SBATCH --mem=214G

echo "Hello world"
sleep 300

```

        chmod +x srun-example.sh

- to submit the job

        sbatch ./srun-example.sh

- to look at currently running jobs: (q to quit)

        smap -i1
        squeue

- to kill job

        scancel <job number>



## A real example

- (from BioLinux) copy your sequences from BioLinux to chinook:

        scp *.fastq <userid>@chinook.alaska.edu:/u1/uaf/<userid>/MSL464/exercise8/

- (back on chinook) download BBTools. This set of Java scripts is widely used for quality control in genome sequencing
        
        wget https://downloads.sourceforge.net/project/bbmap/BBMap_37.93.tar.gz
        tar xvzf BBMap_37.93.tar.gz

- make a new script:

        nano run-bbmap.sh

- make sure to fill in the path/name of the reads you used to assemble your genomes in Exercise 7 for in1, in2. You can also adjust the out1 and out2 as necessary. All BBmap programs will accept FASTA, FASTQ, or GZipped files and work with them automatically based on the file suffix.

```
#!/bin/sh

#need to load the java module. other available modules can be found by typing `module avail`

module load lang/Java/1.8.0_74

./bbmap/bbduk.sh in1=R1.fastq in2=R2.fastq out1=R1.trimmed.fastq out2=R2.trimmed.fastq ref=adapters ktrim=r k=23 mink=11 hdist=1 tpe tbo qtrim=r trimq=10 ftm=5 maq=10 ref=phix k=31 hdist=1 stats=stats.txt threads=24 -Xmx24g

#bbduk.sh in=reads.fq out=clean.fq
 # adapter trimming
# ref=adapters.fa ktrim=r k=23 mink=11 hdist=1 tpe tbo
 # quality trimming
# qtrim=r trimq=10
 # force-trim modulo
# ftm=5
 # quality filtering
# maq=10
 # entropy filtering
# entropy=0.5
# entropy=0.1 entropywindow=50 entropyk=5
 # phiX filtering
# ref=phix.fa k=31 hdist=1 stats=stats.txt
```

- now write a script to run the previous script on the supercomputer

        nano srun-bbmap.sh

```
#!/bin/bash
NODE=t1small
THREADS=24 #max 7 for bio, 24 for t1small, 3 for debug

sbatch --partition=$NODE --ntasks=$THREADS --tasks-per-node=$THREADS ./run-bbmap.sh
```

- make them both executable:

        chmod +x *.sh

- run the script to run the script:

       ./srun-bbmap.sh

- Then run another bbmap program on the output reads: sendsketch uses the MinHash algorithm to match kmers against a database very quickly for rapid identification of taxonomy

       ./bbmap/sendsketch.sh in=R1.trimmed.fastq address=nt
       ./bbmap/sendsketch.sh in=R2.trimmed.fastq address=nt

- Then run another bbmap program on the output reads: tadpole is a very fast contig assembler

        ./bbmap/tadpole.sh in=R1.trimmed.fastq in2=R2.trimmed.fastq out=contigs.fasta

- Then run another bbmap program on the output assembly: bbmap maps the reads to the assembly. This will output an indexed, sorted, bam file

        module load bio/SAMtools/1.5-pic-intel-2016b
        ./bbmap/bbmap.sh ref=contigs.fasta in=R1.trimmed.fastq out=aligned.sam nodisk bamscript=bs.sh; sh bs.sh

- Back in BioLinux, install a viewer for the bam file and open it:

        sudo apt-get install igv
        igv


- Copy your files from chinook to BioLinux

        mkdir exercise8; cd exercise8
        scp "<userid>@chinook.alaska.edu:<path to exercise8>/*" ./

- in IGV, open the contigs.fasta as a reference ("load genome") and then open the aligned_sorted.bam file

- if that doesn't work, go to Firefox in BioLinux and go to the following website: http://bamview.sourceforge.net/
  - click "LAUNCH BamView", click "Run" to allow access, and load the reference and aligned_sorted.bam file



