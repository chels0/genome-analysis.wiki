## What is [Prokka](https://github.com/tseemann/prokka)?
Prokka is a tool for structurally and functionally annotating bacterial, archea and viral genomes. Structural annotation is a way to find different features of the genome while functional annotation tries to find what function the features has, for example what function a gene has. The most important aspect of Prokka in this case is prodigal which finds protein codeing features (CDS).

## How did I run Prokka?
I ran Prokka version 1.12 since that is what the original article used.

The command used was: prokka --outdirr ~/chels/genome-analysis/analysis/03_prokka --prefix assembly ../analysis/01_canu/assembly.contigs.fasta

The [program options](https://github.com/tseemann/prokka) were:

--outdirr : specifies my out directory for the outfiles

--prefix : specifies what prefix the outfiles has

For more detailed code press [here](https://github.com/chels0/genome-analysis/blob/main/code/03_prokka_script.sh)

## Results
The command yielded multiple files, where two are the main results, a [txt file](https://github.com/chels0/genome-analysis/blob/main/analysis/03_prokka/assembly/assembly.txt) file specifying the amount of CDS. CDS = 2569. The other main file is a [gff file](https://github.com/chels0/genome-analysis/blob/main/analysis/03_prokka/assembly/assembly.gff) which contain the [actual features](http://genome.ucsc.edu/FAQ/FAQformat.html#format3) from the annotation in tabular format and can be used to view the annotated genome in a viewing program like IGV and is used in further analysis, step [09 read counting](https://github.com/chels0/genome-analysis/wiki/09-Read-counting-with-Htseq).

## Discussion
When viewing the gff file in IGV, several genes were annotated which is a good sign that everything worked well. The amount of CDS I got was 2569. In the original article they found 2,486 protein coding genes. There is not a big difference meaning the annotation is probably quite ok. In the .gff file the most important features are CDS since that is what I am interested in annotating. This is important further down in the analyses, in step 09.


