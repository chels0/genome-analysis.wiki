## What is Htseq?
Htseq is a software for mapping reads to certain features https://htseq.readthedocs.io/en/master/counting.html#counting. 

## How did I run Htseq?
Firstly, the [.gff file](https://github.com/chels0/genome-analysis/blob/main/analysis/03_prokka/assembly/assembly.gff) from step 03_prokka was edited to not contain the nucleotides with the following bash command:

grep ID ../03_prokka/assembly/assembly.gff | wc -l #print out how many times ID is apparent in file, in this case it was 2624
head -2624 ../03_prokka/assembly/assembly.gff > annotation_without_nucleotides.gff #show first 2624 rows and output to new file

One job was created for each bam-file, resulting in 10 jobs and 10 scripts. The following is example code for one bam file.

Next the command samtools index was used on the bam file in order to make it faster for other commands after: samtools index -@ 2 ${path}/ERR2117290.sorted.bam 

The programming options are the following:





 

Note to self: Glöm ej skriva att jag trimmade bort nukleotider från gff filen
https://htseq.readthedocs.io/en/master/count.html#count
## Results

## Discussion