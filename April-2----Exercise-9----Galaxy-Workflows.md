# Galaxy

Go to https://test.galaxyproject.org/ or https://usegalaxy.org and Register for a new account. They have somewhat different selections of tools, sometimes one might be better or faster than the other.

The goal of this exercise is to make a simple Galaxy workflow to find Archaeal proteins in a metagenomic sample using VSEARCH.

1. download a shotgun metagenome from somewhere likely to contain archaea
  - NCBI-SRA (built into Galaxy)
  - BaseSpace
  - MG-RAST
  - IMG/m

2. download the genome (CDS, ORF, or genes) of an archaeon that you expect to find there
  - NCBI-Genbank
  - NCBI-SRA (built into Galaxy)
  - Ensemblgenomes
  - BaseSpace
  - IMG/edu
  - RAST

3. find archaeal proteins in the metagenome using VSEARCH within Galaxy
  - upload genomes and metagenome to Galaxy if necessary
  - if necessary, convert from FASTQ to FASTA
  - if necessary, call open reading frames (orfs) -- vsearch prefers shorter sequences
  - use vsearch alignment tool to search for archaeal proteins in metagenomic reads
  - parse output file to obtain list of unique archaeal protein accessions

4. once you've verified these commands work individually, put them together in a Workflow.
  - tutorial on basic editing of a workflow: https://wiki.galaxyproject.org/Learn/AdvancedWorkflow/BasicEditing
  - short version:
    - go to Workflow -> Create New Workflow
    - clicking a tool on the left will make a box in the canvas
    - start by inputting data using Inputs
    - the tools are particular about what file formats they take, make sure the uploads, inputs, and outputs match
    - to connect two boxes, drag from the output arrow of one to the input arrow of the next step
    - click the cog in the upper right to save and run the workflow
    - for future workflows, you can 'Extract a Workflow' from your Galaxy history automatically

# PATRIC Metagenomic Binning

1. Upload your metagenome to PATRIC Metagenomic binning services and submit for binning and annotation
2. Look through the bins -- are any archaea there?
