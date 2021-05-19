## MUMmerplot description
MUMmerplot uses data from MUMmer (among others) to generate dot plots between two assemblies. By comparing my assembled genome to another assemble of the same species, I can get an idea of how good my assemble is. Mummer is a software that takes contig data from assembled genomes as input and outputs a mums file that MUMmerplot uses. Mummer compares the genomes. 

## [Quast](https://github.com/ablab/quast) description
Quast is a tool for validating genomes through various parameters. It can be used with or without a reference genome.

## Running MUMmerplot
First, mummer 3.23 was run with the command: mummer -b -c -mum ../../raw_data/reference/OBMB01.fasta ../01_canu/assembly.contigs.fasta > mummer.mums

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

## Running Quast
Quast 4.54 was run with the command: quast.py -R ../../raw_data/reference/OBMB01.fasta --threads 1 ../01_canu/assembly.contigs.fasta

The [program options](http://quast.sourceforge.net/docs/manual.html#sec2.3) used were:
-R: specifies reference genome
--threads: specifies how many nodes to be used

See [script](https://github.com/chels0/genome-analysis/blob/main/code/02_quast_script.sh) for details.

## Results
The results from MUMmerplot is the following image:

![MUMmerplot](https://github.com/chels0/genome-analysis/blob/main/analysis/02_mummerplot/mummer.png)

You can see the two contigs, where one is very small. 

The results from quast is a [pdf](https://github.com/chels0/genome-analysis/blob/main/analysis/02_quast/quast_results/results_2021_04_14_16_35_21/report.pdf) containing information about GC contents, lengths of the contigs, N50 values, missassemblies and more.

## Discussion
The results from Quast and MUMmerplot compliments each other as Quast provides some more technical details about the assembly while MUMmerplot shows graphically how well the assembly matches the reference. The MUMmerplot is split into two equal lines, meaning that the circular DNA of the bacteria got cut at a different place than the reference. But since there is symmetry among the lines, you can see that my assembly matches the reference very well and therefore, assuming that the reference is correct, I can draw the conclusion that my assembly is correct as well. 

Quast shows that the reads all made up 2 contigs, where one is very long. Since the authors of the original article has one short contig which they believed were contamintion, my big contig is probably the entire bacteria genome. The fact that the entire genome was one contigous sequence implies that there is good overlapping.