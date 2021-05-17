## Description of Canu
Software for the assemble of pacbio long reads nanopore long reads. Canu corrects, trims and assembles so nothing prior has to be done. The correction impreves accuracy of thr bases while the trimming will remove the SMRTbell adapter used for sequencing with pacbio and the assembly phase will create contigs of the reads. A coverage of 20x is the minimum for Canu.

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
It is hard to draw any conclusions from the assembly report. The fact that I got 2 contigs is a good sign since that was the same amount as the authors of the original article got.In the report you can see that most reads did not have overlaps, which however is not great
See [02 Validation](https://github.com/chels0/genome-analysis/wiki/02-Validation-w-MUMmerplot-and-Quast) for further discussion.

## Manual questions about the assembly
 
**What information can you get from the plots and reports given by the assembler (if**
**you get any)?**
From the report you can get information about:

 category                w/overlaps  w/o/overlaps
--   -------------------- ------------- -------------
--   Number of Reads             
--   Number of Bases        
--   Coverage                   
--   Median                        
--   Mean                        
--   N50                         
--   Minimum                       
--   Maximum 

you also get a contig graph

** What intermediate steps generate informative output about the assembly?**
You get information on the correction, trimming and unitigging
https://canu.readthedocs.io/en/latest/quick-start.html#find-the-output

**How many contigs do you expect? How many do you obtain?**
I expect 2 contigs because that is what the authors of the original study got. However only one belongs to the bacteria.

**What is the difference between a ‘contig’ and a ‘unitig’?**
Contigs are sets of overlapping reads and unitigs are unique eller nåt sånt jag är förvirrad så diskutera det med någon

**What is the difference between a ‘contig’ and a ‘scaffold’?**
Contigs do not have gaps in them. While scaffolds are a way to connect contigs and there will be gaps
https://en.wikipedia.org/wiki/Scaffolding_(bioinformatics)

**What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?**
K-mers are used to find overlaps between reads. A K-mer of size 5 would mean that you try to match a certain part of a read of sequence size 5 with other reads. Since pacbio reads are very long I could probably use a pretty big k-mer. The advantegous to having a small k-mer is that you will find many overlaps, overlaps you might have missed if you had larger k-mers. However this is also a downfall of a small k-mer since reads that by chance have this sequence will match to the k-mer giving a false overlap. A big k-mer is more specific since the chances of two sequences overlapping a long strech of bp is unlikely. However, you can easily miss overlaps if the overlaps are small.

** Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?**
This step corrects the reads. In Canu it replaces original read sequences with consensus sequences.

**How different do different assemblers perform for the same data?**

**Can you see any other letter appart from AGTC in your assembly? If so, what are
those?**