## [Synteny](https://www.nature.com/scitable/topicpage/synteny-inferring-ancestral-genomes-44022/) description

Synteny is the conservation of chromosomes between to species or strains.

The assembled contig comes from the bacteria Leptospirillum ferriphilum, strain DSM 14647 (here reffered to Leptospirillum ferriphilum). For the synteny analysis, the bacteria  Leptospirillum ferriphilum strain YSK was used. It differs from the Leptospirillum ferriphilum used in this project in a few different ways. The authors of the article state "Many of the genes that are distinct for a particular strain seem to be related to insertions or deletions of mobile elements". THe YSK strain has some gene clusters not present in the assembled species realting to nitrogen fixation.

## ANalysing synteny
This analysis was run locally without any commands in the terminal. The genome from another strain of Leptospirillum ferriphilum was used for the synteny comparison, strain YSK its genome was downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/nuccore/NZ_CP007243.1). 

The file [assembly.contigs.fasta](https://github.com/chels0/genome-analysis/blob/main/analysis/01_canu/assembly.contigs.fasta) from Canu was aligned against the other strain's genome using online [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE=MegaBlast&PROGRAM=blastn&BLAST_PROGRAMS=megaBlast&PAGE_TYPE=BlastSearch&BLAST_SPEC=blast2seq&DATABASE=n/a&QUERY=&SUBJECTS=) with the "Align two or more sequences" box checked. 

## Results
The result from the alignment of the two genomes was a dot plot where the assembly is on the x axis and the other strain is on the y axis.

![](https://github.com/chels0/genome-analysis/blob/main/analysis/04_BLAST_synteny/synteny.png)

## Discussion (FEL SKRIV OM)
There is quite a lot of synteny between the two strains. You can see a clear inversion as well as one big indel, where my assembled genome seem to lack some nucleotides. Shown is also some smaller indels and translocations. This one big indel could be the gene realted to nitrogen fixation as mentioned in the synteny descsription. The line in the top right corner could either be a translocation or just part of the line due to how the bacteria was cut since their genome is circular.

