# Using Docker
![](https://qph.fs.quoracdn.net/main-qimg-4766f732a2151c3a884c5d6aad3f7a9a)

## install Docker
for Ubuntu/BioLinux: https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository

for MacOS instructions: https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac

```
sudo apt-get update

sudo apt-get install \
    linux-image-extra-$(uname -r) \
    linux-image-extra-virtual

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update

sudo apt-get install docker-ce
```
# MetaBAT metagenomic binning

MetaBAT, an efficient tool for accurately reconstructing single genomes from complex microbial communities
https://peerj.com/articles/1165

![](https://dfzljdn9uc3pi.cloudfront.net/2015/1165/1/fig-1-2x.jpg)
![](https://dfzljdn9uc3pi.cloudfront.net/2015/1165/1/fig-2-2x.jpg)
## Running MetaBAT on Docker

1. download reads from 3 related shotgun metagenomes from your favorite sequence repository
2. make them smaller if necessary for the sake of time: `head -n1000000 F1.fastq > F1small.fastq`
3. co-assemble the metagenomes ALL TOGETHER using your favorite assembler
4. map the reads from each metagenome to the coassembly to produced sorted indexed .bam files

e.g. `bbmap.sh in=MG1-R1.fastq.gz in2=MG1-R2.fastq.gz out=MG1-mapped.bam ref=coassembly.fasta bamscript=bs.sh; sh bs.sh;`

5. run MetaBAT to do metagenomic binning from Docker container

e.g. `docker run metabat/metabat:latest runMetaBat.sh coassembly.fasta *.bam`

6. Several FASTA files will be produced if MetaBAT found any genomes

7. Check the taxonomy of the bins (kaiju, sendsketch, etc.) and submit one of the bins to PATRIC for annotation

