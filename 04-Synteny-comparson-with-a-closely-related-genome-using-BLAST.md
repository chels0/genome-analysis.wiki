## What is synteny?
populate this later with info on the bacteria.

## How did I run the synteny comparison?
This analysis was run locally without any commands in the terminal. The genome from another strain of Leptospirillum ferriphilum was used for the synteny comparison. The strain chosen was Leptospirillum ferriphilum YSK and its genome was downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/nuccore/NZ_CP007243.1). 

The file [assembly.contigs.fasta](https://github.com/chels0/genome-analysis/blob/main/analysis/01_canu/assembly.contigs.fasta) from Canu was aligned against the other strains genome using [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE=MegaBlast&PROGRAM=blastn&BLAST_PROGRAMS=megaBlast&PAGE_TYPE=BlastSearch&BLAST_SPEC=blast2seq&DATABASE=n/a&QUERY=&SUBJECTS=) with the "Align two or more sequences" box checked. 

## Results
The result from the alignment of the two genomes was a dot plot:

![](https://github.com/chels0/genome-analysis/blob/main/analysis/04_BLAST_synteny/synteny.png)

## Discussion