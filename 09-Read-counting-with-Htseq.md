##  [Htseq](https://htseq.readthedocs.io/en/master/counting.html#counting. ) description
Htseq is a software for mapping reads to certain features in an assembly. Features can be genes for example. Htseq count can then count how many reads mapped to each feature.

## Running Htseq
Firstly, the [.gff file](https://github.com/chels0/genome-analysis/blob/main/analysis/03_prokka/assembly/assembly.gff) from step 03_prokka was edited to not contain any nucleotides for Htseq count to be able to work. The .gff file contains a sequence at the bottom of the file.

The nucleotides were edited out with the following bash commands:

grep ID ../03_prokka/assembly/assembly.gff | wc -l #print out how many times ID is apparent in file, in this case it was 2624
head -2624 ../03_prokka/assembly/assembly.gff > annotation_without_nucleotides.gff #show first 2624 rows and output to new file

One slurm job was created for each bam-file, meaning 10 individual scripts for each bam file were written. The following is example code for one of the bam file.

The command samtools index was used on the bam file in order to make it faster for other commands after: samtools index -@ 2 ${path}/ERR2117290.sorted.bam 

The [program options](http://www.htslib.org/doc/samtools-index.html) are the following:

-@ specify amount of threads

Next the command htseq-count was used: htseq-count -f bam -r pos -t CDS -i ID -s reverse ${path}/ERR2117290.sorted.bam annotation_without_nucleotides.gff > ERR2117290_mapped_read_counts_batch.txt  

The [Program options](https://htseq.readthedocs.io/en/master/count.html#count) are the following:

-f: format of input data. In this case bam was chosen
-r: specify how paired end data is ordered. In this case it was ordered on position
-t: feature type, in this case CDS
-i: what will be used as feature ID
-s: whether data is strand specfic. In this case it was reverse as seen from original article.

## Results
The results were 10 .txt files with the mapped reads, one for every sample, showing expression counts for each gene.

## Discussion
There is not much to discuss in this part, see [10](https://github.com/chels0/genome-analysis/wiki/10-Differential-expression-analysis-with-DeSeq)for further analysis.