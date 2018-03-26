[Research Computing Services](https://www.gi.alaska.edu/research-computing-systems) (formerly the Arctic Region Supercomputing Center) is a high-performance computer (HPC) cluster based in the Geophysical Institute. You can get *free* access for your projects if you're UAF-affiliated.


![](https://github.com/Ecological-and-Evolutionary-Genomics/eeg2018/raw/master/wiki/Screen%20Shot%202018-03-26%20at%202.57.04%20PM.png)

## Test it out
- login to chinook

        ssh <userid>@chinook.alaska.edu
        cd /import/c1/MSL464/<userid>
        mkdir exercise8
        cd exercise8

- RCS uses a queueing system called 'slurm' to organize jobs and run them in order based on priority

- make a job in text editor:  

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

- download BBTools. This set of Java scripts is widely used for quality control in genome sequencing
        
        wget https://downloads.sourceforge.net/project/bbmap/BBMap_37.93.tar.gz
        tar xvzf BBMap_37.93.tar.gz

- make a new script:

        nano run-bbmap.sh

```
#!/bin/sh

./bbmap/bbduk.sh in1=<R1.fastq> in2=<R2.fastq> out1=<R1.trimmed.fastq> out2=<R2.trimmed.fastq> ref=adapters.fa ktrim=r k=23 mink=11 hdist=1 tpe tbo qtrim=r trimq=10 ftm=5 maq=10 ref=phix.fa k=31 hdist=1 stats=stats.txt" threads=3  -Xmx24g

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

- now write a script to run the script on the supercomputer

        nano srun-bbmap.sh

```
#!/bin/bash
NODE=debug
THREADS=3 #max 7 for bio, 24 for t1small, 3 for debug

sbatch --partition=$NODE --ntasks=$THREADS --tasks-per-node=$THREADS ./run-bbmap.sh
```

- make them both executable:

        chmod +x *.sh

- run the script:

        sbatch ./srun-bbmap.sh




