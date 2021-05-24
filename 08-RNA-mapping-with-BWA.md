## What is [BWA](http://bio-bwa.sourceforge.net/bwa.shtml)?
BWA is a software package for mapping sequences against reference genomes. BWA first constructs an index of the reference genome and then it can use three different algorithms for the mapping. For this project, BWA mem was used. BWA mem is recommended for high quality queries and is faster and more accurate than the other two algorithms. With this software, RNA reads can be mapped to the assembly.

## How did I run BWA?
BWA was first run with the command:

bwa index -p index_mapping assembly.contigs.fasta

Flags meaning:

p - prefix

Then the BWA mem command was used and piped to samtools sort which sorts the output from bwa mem and returns a sorted bam file instead of a large sam file. The command was used in a for loop so that each read could be mapped in the same script. The for loop iterates a .txt file with the prefix of every sample.


for prefix in $(cat prefix_p1_file.txt)

do

bwa mem -t 2 index_mapping /home/chels/genome-analysis/raw_data/RNA_trimmed_reads/${prefix}_P1.trim.fastq.gz /home/chels/genome-analysis/raw_data/RNA_trimmed_reads/${prefix}_P2.trim.fastq.gz | samtools sort -@ 2 -o ${prefix}.sorted.bam -;

done

Flags for bwa mem:

t - threads

Flags for [samtools](http://www.htslib.org/doc/samtools-sort.html):

-@ threads
-o outfile 

See [code](https://github.com/chels0/genome-analysis/blob/main/code/08_bwa_script.sh) for details

## Results
The results were one bam file for each read

## Discussion
There is not much to discuss. See [09 Read counting](https://github.com/chels0/genome-analysis/wiki/09-Read-counting-with-Htseq) for more discussion
