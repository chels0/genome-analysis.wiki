## What is MUMmerplot?
MUMmerplot uses data from MUMmer (among others) to generate dot plots between two assemblies. By comparing my assembled genome to another assemble of the same species, I can get an idea of how good my assemble is. Mummer is a software that takes contig data from assembled genomes as input and outputs a mums file that MUMmerplot uses. Mummer compares the genomes. 

## What is [Quast](https://github.com/ablab/quast)?
Quast is a tool for validating genomes through various parameters. It can be used with or without a reference genome.

##How did I run the validations?
I first ran mummer 3.23 with the command: mummer -b -c -mum ../../raw_data/reference/OBMB01.fasta ../01_canu/assembly.contigs.fasta > mummer.mums

The [program options](http://mummer.sourceforge.net/manual/#program) used were:

-b: "computes forward and backwards complement matches"

-c: "Reports the query position of a reverse match relative to the forward strand of the query sequence"

