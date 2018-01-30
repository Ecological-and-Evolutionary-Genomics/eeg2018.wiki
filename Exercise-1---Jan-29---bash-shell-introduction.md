The goal of this exercise is to use some common commands to manipulate text files. To complete the exercise you will provide a script (a sequence of commands in a text file) that could be executed to do the following tasks. The script should be commented (with a # at the beginning of each comment line) to tell the reader what is happening. The exercise is open note/manpage/internet/friend (as long as you're not disturbing others).

*Your script should do the following:*  
1\. Go to your home directory.  
2\. Make a new directory called `exercise1`.  
3\. Go to the new directory.  
4\. Download the file `ex1.txt` from Github using the following command:  
         on linux: `wget https://raw.githubusercontent.com/rec3141/eeg2016/master/exercise1/ex1.txt`  
         on mac: `curl -o ex1.txt https://raw.githubusercontent.com/rec3141/eeg2016/master/exercise1/ex1.txt`  
5\. Preview the file `ex1.txt`.

When you preview it, you see that it is a FASTA-like file where each line has an identifier and a DNA sequence separated by a tab character:

    >sequence2	ATCGATCGATCGTAGCTAGCTAGCTAGCTAGCTAGTCGATCGATCGTATCGTAGCTATCGATCAGCGTATCGTACG
    >sequence1	ACGGTACGTATCTGACGTACGAGCGTACGTACGTAGTCAGTAGTCAGTACTACTACGTACGTATCGACTGATCAGC
    >sequence5	TACGTATCTGACGTACGAGCGTACGTACGTAGTCAGTAGTCAGTACTACTACGTACGTATCGACTGATCAGCTAGC
    >sequence3	CGGTACGTATCTGACGTACGAGCGTACGTACGTAGTCAGTAGTCAGTACTACTACGTACGTATCGACTGATCAGCT
    >sequence4	GTACGTATCTGACGTACGAGCGTACGTACGTAGTCAGTAGTCAGTACTACTACGTACGTATCGACTGATCAGCTAG  
    ...

6\. Count the number of lines in `ex1.txt`.  
7\. Sort `ex1.txt` by sequence identifier and save the output to a new file called `seqs.sort.fa`

The syntax to read `file.txt` line by line and do something with each line is shown below. This example echoes (prints out) each line, followed by a blank line, and appends each to a file called `newfile.txt`:

    while read myline; do
      echo $myline >> newfile.txt
      echo "" >> newfile.txt
    done < file.txt

8\. Use the construction above to output each line of `seqs.sort.fa` two times, with each line separated by a blank line, and save everything to a new file called `seqs.dup.fa`.  
9\. Output the non-blank lines from `seqs.dup.fa` and dereplicate them into a new file called `seqs.uniq.fa`.  
10\. Count the number of unique DNA sequences in the file `seqs.uniq.fa` and output the value to a file in your home directory called `ex1-answer.txt`.  
11\. Delete all of the files that have names beginning with `seqs`.  
12\. Delete the folder `exercise1` and everything remaining inside of it.  