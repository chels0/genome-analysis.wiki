## What is MUMmerplot?
MUMmerplot uses data from MUMmer (among others) to generate dot plots between two assemblies. By comparing my assembled genome to another assemble of the same species, I can get an idea of how good my assemble is. Mummer is a software that takes contig data from assembled genomes as input and outputs a mums file that MUMmerplot uses. Mummer compares the genomes. 

## What is [Quast](https://github.com/ablab/quast)?
Quast is a tool for validating genomes through various parameters. It can be used with or without a reference genome.

## How did I run MUMmerplot?
I first ran mummer 3.23 with the command: mummer -b -c -mum ../../raw_data/reference/OBMB01.fasta ../01_canu/assembly.contigs.fasta > mummer.mums

The [program options](http://mummer.sourceforge.net/manual/#program) used were:

-b: "computes forward and backwards complement matches"

-c: "Reports the query position of a reverse match relative to the forward strand of the query sequence"

-mum: "computes matches that are unique in reference and in query"

To create the dotplot I ran the command: mummerplot -R ../../raw_data/reference/OBMB01.fasta -Q ../01_canu/assembly.contigs.fasta --png -p mummer mummer.mums

[The program options:](http://mummer.sourceforge.net/manual/#mummerplot) used were:

-R: Specifies reference when there are multiple contigs
-Q: specifies query when there are multiple ontigs
--png: Generate .png image of the dotplot
-p: prefix

See [script](https://github.com/chels0/genome-analysis/blob/main/code/02_mummer_script.sh) for details.

## How did I run Quast?
I ran Quast 4.54 with the command: quast.py -R ../../raw_data/reference/OBMB01.fasta --threads 1 ../01_canu/assembly.contigs.fasta

The [program options](http://quast.sourceforge.net/docs/manual.html#sec2.3) used were:
-R: specifies reference genome
--threads: specifies how many nodes to be used

See [script](https://github.com/chels0/genome-analysis/blob/main/code/02_quast_script.sh) for details.



