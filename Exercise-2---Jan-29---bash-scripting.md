The goal of this exercise is to practice converting data from one format into another from the command line.  

You will use the data you downloaded during the [[Intro to Basespace | Jan-25---Into-to-BaseSpace]].

1\. Convert FASTQ text into fake-FASTA text.

*example FASTQ format*  

    @EAS54_6_R1_2_1_413_324  
    CCCTTCTTGTCTTCAGCGTTTCTCC  
    +  
    ;;3;;;;;;;;;;;;7;;;;;;;88  
    @EAS54_6_R1_2_1_540_792  
    TTGGCAGGCCAAGGCCGATGGATCA  
    +  
    ;;;;;;;;;;;7;;;;;-;;;3;83  

*expected fake-FASTA format, with id and sequence separated by tab character (\t)*

    >EAS54_6_R1_2_1_413_324	CCCTTCTTGTCTTCAGCGTTTCTCC  
    >EAS54_6_R1_2_1_540_792	TTGGCAGGCCAAGGCCGATGGATCA  

2\. Your script from [[Exercise 1|Jan-23---Exercise-1]] should be able to use the output from this script to sort the sequences by ID and count the number of unique sequences.

3\. Convert fake-FASTA format into real FASTA format

*expected FASTA format, with id and sequence separated by newline character (\n)*

    >EAS54_6_R1_2_1_413_324  
    CCCTTCTTGTCTTCAGCGTTTCTCC  
    >EAS54_6_R1_2_1_540_792  
    TTGGCAGGCCAAGGCCGATGGATCA  

4\. Commit your script to your repository (should be named `exercise2/FirstName.sh`), then submit it as a pull request.

5\. If you run into trouble, look in the [[Exercise 2|https://github.com/rec3141/eeg2016/tree/master/exercise2]] repository for other solutions.

6\. Run your solution or an existing solution on the [[test data|Jan-25---Into-to-BaseSpace]]. Submit the result of `head -n 100` when run on the converted FASTQ file to your repo as `exercise2/FirstName.fa`
