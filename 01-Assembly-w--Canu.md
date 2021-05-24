## Description of Canu
Software for the assemble of pacbio long reads nanopore long reads. Canu corrects, trims and assembles so nothing prior has to be done. The correction improves accuracy of the bases while the trimming will remove the SMRTbell adapter used for sequencing with pacbio and the assembly phase will create contigs of the reads. A coverage of 20x is the minimum for Canu.

## Running Canu
Canu version 2.0 was run with the command: 

canu -p assembly -d analysis/01_canu/ genomeSize=3m -pacbio raw_data/DNA_raw_data/ERR2028*.

[Program options](https://canu.readthedocs.io/en/latest/tutorial.html#tutorial)
-p prefix 

-d outdirectory

-genomesize is size of genome

-pacbio specifies pacbio data

See [script](https://github.com/chels0/genome-analysis/blob/main/code/01_canu_script.sh) for more detailed code

## Results
The results were several files, for example a fasta file with the contigs, [a report](https://github.com/chels0/genome-analysis/blob/main/analysis/01_canu/assembly.report), unitigs and others. The report states a couple of things about my results, for example how many contigs I have, how many reads have overlaps and so on. The most important result is the [contigs.fasta](https://github.com/chels0/genome-analysis/blob/main/analysis/01_canu/assembly.contigs.fasta)  file, which contains the contigs used for further analysis. 

## Discussion
It is hard to draw any conclusions from the assembly report. The fact that I got 2 contigs is a good sign since that was the same amount as the authors of the original article got. See [02 Validation](https://github.com/chels0/genome-analysis/wiki/02-Validation-w-MUMmerplot-and-Quast) for further discussion.